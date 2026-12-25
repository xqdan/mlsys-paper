# AutoKernel 事实简报（写作素材，禁止编造数字）

> 来源：`/tmp/papers/autokernel.txt`（arXiv:2612.38023v1）。下文所有数字均直接摘自论文原文，未做推算或四舍五入改写。

---

## 1. 题录信息

| 字段 | 原文 |
|------|------|
| **Title** | AutoKernel: Crossing the Opaque Custom-Call Wall via HLO-Boundary-Aware Bi-Level Optimization on Cloud TPU v7x |
| **Author** | Rabimba Karanjai |
| **Correspondence** | rkaranjai@paypal.com |
| **Affiliation** | PayPal AI |
| **Date** | December 2026 |
| **arXiv** | 2612.38023v1 [cs.AR] 22 Dec 2026 |
| **License** | CC BY-NC-ND 4.0 |
| **系统名** | AutoKernel / `autokernel`（实现版本 **v0.3.2**） |

---

## 2. 问题背景与痛点（为何 custom-call / opaque wall 失效）

### 2.1 核心矛盾：孤立算子加速 ≠ 全图加速

- 自动 kernel 合成在 **isolated micro-benchmarks** 上优化，假设局部加速可在全模型中叠加。
- 在 **Cloud TPU** 上的 **whole-graph XLA compilation** 下，该假设失败：注册自定义 **Pallas** kernel 会插入 **opaque compiler barrier**，切断 **matrix-unit epilogue fusions**，并引入与周围编译代码的 **tensor tile-layout mismatches**。

### 2.2 标志性反例（sign-reversal paradox）

- Pallas **RMSNorm** kernel（`k01`，部署为 `K1`）孤立配对加速 **1.14×**（文中亦写 **1.139×**），在 **95%** vector-ALU utilization。
- 但在编译后的全图中：
  - 编译 **prefill** 最高可慢 **9%**（Cloud TPU v7x）。
  - 孤立消融：Gemma-4-E2B 慢 **4.3%**（**0.957×**），Qwen3-4B 慢 **9.0%**（**0.910×**）。
  - **N=6** 平衡试验：分别慢 **2.9%** 与 **9.3%**。
  - LoRA 微调中跨架构 **sign flip**：拖慢 Gemma-4-E2B，加速 Qwen3-4B。

### 2.3 Opaque `tpu_custom_call` 的三项结构代价

1. **Epilogue severance（MXU 输出后融合切断）**
   - 把 SwiGLU/GeGLU 包进 custom call → XLA 无法把激活接到前序 MXU epilogue。
   - 两个全宽中间投影 `[B·S, D_inter]` 必须物化到 HBM。
   - 静态 VMEM 超预算 → 编译失败：`RESOURCE_EXHAUSTED (e1001: CompileTimeScopedVmemOom)`。
   - 未 tiling 的 Pallas MLP 试点：**4/4** 编译单元失败；请求 **36–57 MiB** vs 预算 **32–44 MiB**。
   - 即使 **2D-tiled** 进 VMEM（`NEG_tiled`），下游 HBM traffic 仍膨胀 **25% 到 76%**（硬件归因：Gemma-4 **+25.0%**，Llama-3.2 **+76.2%**）。

2. **Tile-layout mismatch：`T(8,128)` vs `T(16,128)`**
   - TPU v7x 上，XLA 对周围 bf16 2D activations 使用 `{1,0:T(8,128)(2,1)}`（匹配 VPU **8-sublane × 128-lane**）。
   - HBM-resident 2D Pallas Mosaic calls（`M ≥ 16`）输出 `{1,0:T(16,128)(2,1)}`。
   - 当 activations spill 到 HBM（`B·S ≥ 512`）时，每个 custom-call 边界需插入 `as_strided` flatten、copy retiling、async copy-done。
   - XProf：对 HBM-resident activations，data-formatting time 膨胀 **5.4×**，HBM evictions 膨胀 **24.7×**（跨 Gemma-4 的 **242** 个 normalization boundaries）。

3. **Cost-model opacity + VMEM contention**
   - XLA 对 opaque custom call 记 **zero FLOPs** 和 **zero bytes** → 盲化 roofline 与 overlap scheduling。
   - custom-call scratch 与 XLA unscoped VMEM allocator 争抢共享 **65,472 KiB** on-chip pool。

### 2.4 现有方案也过不了这堵墙

**OpenXLA Tokamax（B3）审计：**
- TPU v7x 上 **无** Mosaic TPU kernels 覆盖 RMSNorm、gated MLPs、或 single-token GQA decode attention。
- 唯一重叠 Mosaic kernel：fused linear cross-entropy。
  - 非 2 的幂词表（如 Qwen3-4B）上慢 **8.9× 到 12.7×**（Table 3 中相对 B1 为 **12.65×**：87.55 vs 6.92 ms）。
  - 省略 logit softcapping：Gemma-4-E2B 上 **+9.3 nats** loss error（Table 3 细写 **+9.342** / **+9.410**）。
  - 误算 prompt-masked loss denominators（`ignore_index=-100`）。

**抬高 XLA scoped-VMEM 限额（B2）反而更差：**
- 为 custom-call scratch 预留 **60 MiB** → 饿死 XLA unscoped VMEM allocator。
- 训练 step latency 增加 **7.9% 到 16.3%**（与 custom Pallas 组合时 **>20%**；细写 Gemma-4 训练 **+16.3%**，与 Pallas 组合 **+20.5% 到 +23.1%**；Qwen3-4B **+7.9%**）。
- Gemma-4 prefill：**18.82 → 19.79 ms（+5.2%）**；train：**47.62 → 55.39 ms（+16.3%）**；Qwen3 train：**67.93 → 73.28 ms（+7.9%）**。
- `scoped_vmem_limit_kib ∈ {49,152, 61,440}` KiB。

### 2.5 即使完全避免 custom call，stock `torch.compile`（B1）仍留下三大瓶颈

1. **128× Mosaic FlashAttention query padding（S=1 decode）**
   - `q_len=1` 时 query 从 `[B, H_q, 1, D]` 零填充到 `[B, H_q, 128, D]`；KV 长度 pad 到 128 或 256 的倍数。
   - 浪费 **99.2%（127/128）** 的 MXU rows。
   - 占 active TensorCore time 的 **46.4% 到 70.8%**。

2. **Hugging Face StaticCache 的 Python-integer guard breaks**
   - `transformers 5.17.0` 中 `StaticSlidingWindowLayer` 每 decode step 递增 Python int `cumulative_length` → 打碎 TorchDynamo guards。
   - Gemma-4-E2B 一个编译 decode step 碎成 **3,408** 个 eager `tt_jit_*` micro-modules（**77.17 ms/step**，**88.1%** TensorCore idle）。

3. **多 GiB 词表 logit + per-layer embedding 物化**
   - 完整 bf16 logits `[B·S, V]` + fp32 softmax gradients：`6·B·S·V` bytes；在 `B·S=2,048, V=262,144` 时达 **3.0 GiB**。
   - Gemma-4-E2B 的 **35** 个 PLE tables 在全图 backward 中分配 **4.48 GiB** dense gradient scatter buffers。

### 2.6 论文核心教训（原文意）

> Before synthesizing a faster kernel, the optimizer must decide whether crossing the custom-call boundary pays off at all.

---

## 3. 核心方法与架构

### 3.1 总体：HLO-Boundary-Aware Bi-Level Optimization

把全模型 TPU 优化表述为 **bi-level problem**：
- **外层（outer）**：图边界选择 / 剪枝（`plan_outer_search`）——决定是否跨越 custom-call。
- **内层（inner）**：对幸存瓶颈做最低开销补救：图级 dispatch 修复、代数 scan 重写、或 on-chip Pallas 合成。

五个候选算子族：
`ℱ = {mlp_gated, rmsnorm, decode_sdpa, lm_head_ce, ple_embedding_bwd}`

外层决策 `z_f ∈ {0,1}`；内层微架构配置 `θ_f`（block dims、VMEM staging、pipeline、VREG unrolling）。

目标（Eq. 1）：最小化 `T_step + λ_r · M_peak`，约束 `M_peak ≤ M_cap`、scoped VMEM、parity `𝒟_parity ≤ ε_r`。
- 推理（prefill/decode）：`λ_r = 0`
- 训练：`λ_train > 0`（用 step-time 噪声余量换多 GiB HBM）

### 3.2 外层选择器：结构 HLO 签名 + 剪枝门

从单次 **3-step** baseline XProf `get_hlo_stats` + 静态 PyTorch module census 构造：

```
σ_f = (s_f, κ_f, c_f, m_f, ρ_f^pad, τ_f^tile, B_f^hbm)
```

| 符号 | 含义 |
|------|------|
| `s_f ∈ [0,100]` | active TensorCore self-time share（排除 IDLE 与 child sub-ops） |
| `κ_f ∈ {0,1}` | 是否位于 XLA `kOutput`（convolution）fusion |
| `c_f` | dynamic HLO op count |
| `m_f` | PyTorch submodule count；碎片比 `φ_f = c_f / max(1, m_f)` |
| `ρ_f^pad = 128 / max(1, q_len)` | Mosaic decode query-padding 浪费 |
| `τ_f^tile ∈ {1.0, 2.0}` | HBM sublane retiling 因子（`B·S≥16` 时 2.0；VMEM-resident `S=1` decode 为 1.0） |
| `B_f^hbm` | 物化 HBM 缓冲体积估计（训练 logits+fp32 grads：`6·B·S·V` bytes） |

阈值：`s_min = 1.5%`；mode `m = compile`。

#### Algorithm 1 四条确定性规则

| 规则 | 条件 | 动作 / score |
|------|------|----------------|
| **Rule 1 Epilogue gate (H1)** | `κ_f=True`（尤其 mlp_gated） | `prune_epilogue`，score **−100** |
| **Rule 1b Layout gate** | `f=rmsnorm` 且 `τ_tile ≥ 1.5`；除非 `r=train ∧ s̄_f ≥ 0.045% ∧ φ_f ≥ 4.0` | `prune_layout_mismatch`，score **−50** |
| Rule 1b 校准分离 | Qwen3-4B train：`s̄=0.055%, φ=6.78×` 保留；Gemma-4-E2B：`s̄=0.036%` 剪；Llama-3.2-3B：`s̄=0.011%` 剪 | — |
| S=1 decode 例外 | `τ_tile=1.0` 且 `c_f ≥ 100` 且 `φ_f ≥ 1.5` → rmsnorm 可通过 | — |
| **Rule 2 Decode padding** | `ρ_pad ≥ 8.0` 且 `s_f ≥ 1.5%` | `select`；`score = 1.125 s_f + 0.1 min(ρ_pad, 128)` |
| **Rule 3 Low-impact** | 非 frag_dec 且 `s_f < 1.5%` 且 `B_hbm < 1024 MiB` | `skip_low_impact` |
| lm_head_ce 过滤 | `r≠train` 或 `B_hbm < 64 MiB` | skip |
| **Rule 4 PriorityScore** | 其余 | `lm_head_ce: 0.45 s_f + 0.875 B_hbm/256`；`ple_embedding_bwd: 0.90 s_f + B_hbm/512` |

**部署策略 `AK_gated`：** 当选中 K3 时 **共激活 K1+K3**（捕获超加性 VMEM 收益；即使较浅 checkpoint 的 standalone rmsnorm `c_f < 100`）。

### 3.3 内层 LLO-guided Pallas 合成（k01 / K1）

硬件引导低层爬山，用 XProf **Low-Level Optimizer (LLO)** `get_llo_analysis`。
形状：`[4, 512, 1536]` bf16；基线 JAX bf16→fp32 paired harness **29.455 μs**（表中写 **29.46 μs**）。

#### Table 1：内层合成轨迹

| Stage | Strategy / Tile | Paired (μs) | Speedup | Custom (μs) | VALU Util. | VREG Spills |
|-------|-----------------|-------------|---------|-------------|------------|-------------|
| Base | JAX bf16→fp32 | 29.46 | 1.000× | – | – | – |
| Iter 1 | VMEM 1-pass (512, 64) | 27.28 | 1.080× | 4.183 | 90.9% | 750 |
| Iter 2 | emit_pipeline (256, 8) | 29.54 | 0.979× | 6.240 | 47.2% | 359 |
| **Iter 3** | **2-way VREG + FP32 w** | **26.09** | **1.139×** | **4.064** | **95.0%** | **535** |
| Iter 4 | 0-spill stream_vmem | 27.37 | 1.092× | 4.546 | 94.6% | 0 |

微架构教训：
1. 隐式 BlockSpec DMA 优于 nested pipelining（Iter 2 产生 **5,904** 冗余 VMEM→VMEM load/store；VALU **47.2%**）。
2. 可控 VREG spill 优于零 spill 重算：Iter 3 有 **535** spills（**2.09 MiB** 到 on-chip VMEM），**95.04%** static VALU；Iter 4 消除 spill 使 `VECTOR_UNPACK` **775 → 1,541**，打断 **160** fused multiply-adds，VLIW bundles 扩 **28%**，执行慢 **11.9%**。

### 3.4 系统组件 K1–K4 + 图修复（按边界开销从低到高）

#### （i）图与 dispatch 修复

**Branchless StaticCache Compilation（cache patch）**
- 用 persistent 0-D on-device tensor + branch-free `torch.minimum`/`torch.clamp` 替代 Python int。
- Figure 2(a) Gemma-4 decode（`B=8, KV=512`）：**3,408** micro-modules → 单一 HLO；**77.17 → 6.29 ms（12.26×）**。

**K3：FP32-Score Unpadded GQA Decode**
- 注册 `"autokernel_tpu"` attention backend。
- `q_len > 1`：委托原生 Mosaic FlashAttention；`q_len=1`：grouped-query reshape `[B, H_kv, G, 1, D]`，无 KV replication，exact unpadded einsum（native XLA）。
- Gemma-4 使用 unscaled QK-normed attention（`scaling=1.0`，`D ∈ {256,512}`），pre-softmax `|QK^⊤| ≈ 300`；bf16 ULPs=**2.0**，bf16 einsum 把 128-step greedy agreement 降到 **72.7%**。
- K3 把 Q/K 升到 **float32** 做 score，V 保持 bf16 → **97.66% 到 99.22%** 128-step agreement。
- 阶梯续：K3 后 **6.29 → 3.89 ms（19.84× cumulative）**；再加 K1 → **3.60 ms（21.47× cumulative，37.3% HBM roofline）**。

**Zero-Graph-Break Input Embedding Boundary**
- 未缩放 `nn.Embedding`（Qwen3-4B、Llama-3.2-3B）在 `B·S=1,024` 时，HLO gather 直进 layer-0 Pallas → tpu7x buffer-aliasing 缺陷（`val_ppl > 10^5`）。
- 挂非持久 0-D device scale buffer（**1.0**）插入单个 `aten.mul`；Gemma-4 预缩放 embedding 无需 guard。

#### （ii）代数内存削减

**K2：Token- and Vocab-Chunked Scan Cross-Entropy**
- 不用 2D Pallas（要求 V 可大 2 的幂分块）；用 XLA-compiled `jax.lax.scan`。
- token blocks：`c = 512` 或 `128`；内层 online log-sum-exp vocab chunking：最多 **32,768** columns/step。
- 可选 Gemma-4 softcapping：`z ← cap · tanh(z/cap)`；exact boolean-masked `ignore_index=-100`；LoRA 冻结 lm_head 时跳过 `dW`。
- Qwen3-4B：`V=151,936=128×1,187`（prime-factorized）。

**K4：Per-Layer Embedding Freeze**
- Gemma-4-E2B **35** PLE tables → **4.48 GiB** dense scatter-add grad buffers。
- 全参/head-frozen 微调时冻结 `embed_tokens_per_layer`；标准 LoRA 下 K4 为 no-op（HBM 节省仅来自 K2）。

#### （iii）VMEM-resident Pallas

**K1：1D-Weight FP32-Staged Paired Pallas RMSNorm**
- 在 Pallas 外把 1D weight `w∈ℝ^H` reshape 成 `[1,H]` → XLA 发出 **227** 个 standalone reshape，耗 **477.14 μs**（active decode 的 **7.36%**，是 Pallas kernel **82.94 μs** 的 **5.75×**）。
- 改为 native 1D `pl.BlockSpec((d,), lambda i: (0,))` → reshape **0** ops / **0.00 μs**。
- Mosaic on tpu7x（`jax 0.11.2`, `libtpu 0.0.50`）禁止 1D packed bf16 VMEM 的 sublane broadcast → 在 prologue 无条件把 weight stage 到 `pltpu.VMEM((d,), jnp.float32)`，fp32 乘再终端 bf16 downcast。
- 四个 forward/backward kernels（含 fused residual、unscaled Gemma-4 V-norm）均预注册，避免 AOTAutograd schema-inference graph breaks。

**NEG_tiled（负对照）**
- 2D VMEM-tiled Pallas SwiGLU/GeGLU forward–backward VJP；`block_m × block_n` 严格落在 **65,472 KiB** scoped VMEM 内，隔离 epilogue severance（无 e1001 OOM 混淆）。

### 3.5 硬件细节（Cloud TPU v7x / Ironwood，单 TensorCore）

| 指标 | 数值 |
|------|------|
| MXU | dual **128×128** systolic |
| Peak bf16 | **1,028.75 TFLOP/s** |
| VPU/VALU | **128-lane, 8-sublane** |
| Merged scoped VMEM S(1) | **65,472 KiB（63.94 MiB）** |
| Usable HBM | **94.74 GiB** |
| Peak HBM BW | **3,433.23 GiB/s** |
| bf16 ridge point | **279.085 FLOP/byte**（`1,028.75×10^12 / 3,686.4×10^9`） |
| 另有 | SparseCore offload（gather/scatter embeddings） |

编译栈：
- **B0** `DeferAndFuse`：lazy per-step clusters
- **B1** `torch.compile(backend="tpu")`：TorchDynamo + AOTAutograd → stable HLO → XLA → PJRT
- Pallas Mosaic TPU target `pltpu`，经 `torch.tpu.pallas.jax_op` 暴露

HLO 两类主融合：
- **kOutput**：elementwise epilogues 直接进 MXU 输出流（如 SwiGLU / GeGLU）
- **kLoop**：无法挂 MXU 的 reductions / pointwise（如 RMSNorm）

---

## 4. 实验设置（硬件、模型、基线、配置；精确数字）

### 4.1 硬件与软件栈

- **硬件**：单个 Google Cloud TPU v7x core（上表规格）
- **软件**：`torch 2.13.0+cpu`；`torch_tpu 0.2.0`；`jax 0.11.2`；`libtpu 0.0.50`；`transformers 5.17.0`；`openxla/tokamax` pinned to jax 0.11.2；`xprof 2.24.2`
- 单元测试：**57/57** automated pytest 通过

### 4.2 模型（Table 2 架构普查）

数据集：packed **Salesforce/wikitext**（`wikitext-2-raw-v1`）；Gemma-4 instruction-tuned 用 `bos_token_id=2` packing。

| Attribute | Gemma-4 | Qwen3-4B | Llama-3.2* |
|-----------|---------|----------|------------|
| Checkpoint | `google/gemma-4-E2B-it` | `Qwen/Qwen3-4B` | `unsloth/Llama-3.2-3B-Instruct`（held-out） |
| Text parameters | **4.63 B**（摘要亦写 4.6 B） | **4.02 B**（摘要 4.0 B） | **3.21 B**（摘要 3.2 B） |
| Transformer layers | **35**（hetero.） | **36**（dense） | **28**（dense） |
| Attention `(H_q:H_kv, D)` | **8:4**, **256/512** | **32:8**, **128** | **24:8**, **128** |
| RMSNorm modules (H) | **242**（256..1536） | **145**（128, 2560） | **57**（3072） |
| Vocab V (softcap) | **262,144**（**30.0**） | **151,936**（none） | **128,256**（none） |
| LoRA modules / params | **205 / 24.16 M** | **252 / 33.03 M** | **196 / 24.31 M** |
| Prefill (4,512) B0→B1 (ms) | **56.27 → 18.82** | **39.94 → 32.20** | **→ 24.96** |
| Decode§ (8,1) B0→B1 (ms) | **35.57 → 4.34** | **→ 11.43** | – |
| Train (2,512) B0→B1 (ms) | **238.89 → 47.62** | **143.93 → 67.93** | – |
| Train (2,512) B2 60 MiB (ms) | **55.39 (+16.3%)** | **73.28 (+7.9%)** | – |

Gemma-4 额外细节：alternating 256-dim sliding-window 与 512-dim global attention（`scaling=1.0`）；**35** PLEs；**20** double-wide GeGLU MLPs。

### 4.3 策略与基线

**AutoKernel 策略：**
- `AK_gated`：HBM-resident prefill/LoRA 剪掉 K1；VMEM-resident decode 共激活 K1+K3
- `AK_full`：无条件开 K1（对应 Algorithm 1 在 Qwen3-4B LoRA 上的选择）

**六类基线/对照：**
| ID | 含义 |
|----|------|
| B0 | DeferAndFuse |
| B1 | stock `torch.compile(backend="tpu")`（主基线） |
| B2 | B1 + `--xla_tpu_scoped_vmem_limit_kib ∈ {49152, 61440}` |
| B3 | openxla/tokamax Mosaic TPU kernels |
| K1_fwd | forward-only Pallas RMSNorm + AOTAutograd decomposed backward |
| NEG_tiled | 2D VMEM-tiled Pallas SwiGLU/GeGLU VJP |

### 4.4 隔离与统计协议

- 每个 benchmark cell：新鲜 OS subprocess；隔离 `JAX_COMPILATION_CACHE_DIR`；零 pre-patch eager warmup。
- Gemma-4-E2B & Qwen3-4B：**N=6** counterbalanced AB/BA pairs（共 **96** subprocesses）；exact two-sided Wilcoxon；`p_min = (1/2)^5 = 0.03125`；10,000-resample bootstrap 95% CIs。
- Llama-3.2*：因 shared tpu7x nodepool scaled to zero，仅做 parity、100-step LoRA、**14** isolated whole-model ablations、XProf audits、zero-shot selector——**无 N=6**。
- 评估范围：单 Cloud TPU v7x core；compiled Hugging Face StaticCache decode；非 multi-chip collectives、非 paged continuous-batching。
- 汇总规模： **42** isolated-subprocess ablations；**96** counterbalanced trials；**128**-prompt perplexity audits；**100**-step LoRA（AdamW，Loshchilov & Hutter 2019）。
- LoRA 默认：`B=4, S=256, r=16, α=32, lr=2e-4`，compiled foreach AdamW。
- Ablation shapes：prefill/train_lora `B=4, S=512`；decode_kv `B=4, S=1, KV=512`。
- B1 相对 B0：prefill **1.24× 到 2.99×**；stateless decode **8.20×**；training **2.12× 到 5.02×**。

---

## 5. 主要结果表（精确数字）

### 5.0 摘要级 headline 数字

- 编译自回归 decode 加速：**1.21× 到 1.82×**（counterbalanced；配对中位数 Table 6 写 **1.206×** 与 **1.822×**）
- Held-out Llama-3.2：standalone **1.47×**（K3）；co-activated **1.60×**（K1+K3；Table 5 细写 **1.468× / 1.599×**）
- LoRA peak memory 最多降 **3.0 GiB**（at step-time parity）
- 相对 OpenXLA Tokamax cross-entropy：**1.6× 到 8.9×**（Table 3：**1.57× / 8.86× / 2.49×**）
- Outer selector：在全部 **6/6** calibrated model–regime pairs 上选最优或统计打平；捕获每个一致加速、剪掉每个 standalone 与一致回退

### 5.1 Figure 1 / XProf 3-step active TensorCore HLO（StaticCache decode）

`AK_gated` 消除 **100%** 的 128×-padded FlashAttention 与 pad/broadcast overhead：

| Model | 前后 (ms) |
|-------|-----------|
| Gemma-4 | **13.5 → 6.5** |
| Qwen3-4B | **43.6 → 14.4** |
| Llama-3.2* | **17.3 → 9.2** |

端到端 StaticCache decode 孤立消融加速：**1.192× 到 1.794×**。

### 5.2 Table 3：Tokamax (B3) vs B1 vs AK_K2（c=512）

设置：2,048 pretrained WikiText-2 hidden states（forward+backward）。

| Model (V, cap) | B1 (ms) | B3 (ms) | AK_K2 (ms) | AK vs B3 | B3 Unmask \|ΔLoss\| | B3 -100 \|ΔLoss\| |
|----------------|---------|---------|------------|----------|--------------------|-------------------|
| Gemma-4 (262k, 30) | 8.56 | 22.67 | **14.47** | **1.57×** | 9.342 | 9.410 |
| Qwen3 (152k, none) | 6.92 | 87.55 | **9.88** | **8.86×** | <10^{-4} | 0.105 |
| Llama-3 (128k, none) | 7.50 | 24.49 | **9.84** | **2.49×** | <10^{-4} | 0.013 |

补充：
- Qwen3 上 B3 相对 B1 **12.65×** 更慢；相对 AK_K2 **8.86×** 更慢。
- AK_K2 使 working logit buffer **4×** 缩小（**2,374 → 593.5 MiB**；`c=256` 时 **8×**）。
- AK_K2 与 B1 loss 匹配：六项检查内 **<10^{-5}** nats（文中亦写 **4×10^{-6}**）。

### 5.3 Table 4：数值一致性与 100-step LoRA

设置：128 WikiText-2 val seq（S=256，**32,640** target tokens）；128-step StaticCache greedy decode（`B=1, KV:128→256`）；100-step LoRA（`B=4,S=256,r=16,α=32`）。

**Gemma-4-E2B**

| Policy | Prefill val_ppl | Prefill Top-1 | Decode MAE / Mean KL | Decode Top-1 | LoRA Loss Step1→100 | Traj. MAE | Post-LoRA val_ppl (Rel. Δ) |
|--------|-----------------|---------------|----------------------|--------------|---------------------|-----------|----------------------------|
| B1_compile | 244.3669 | 1.0000 | – | – | 6.0583→2.7922 | 0.000000 | 14.2138 (0.000%) |
| **AK_gated** | **244.3669** | **1.0000** | 0.1237 / 0.00166 | **0.9766** | 6.0506→2.8131 | **0.005982** | **14.3096 (0.674%)** |
| AK_full | 244.1835 | 0.9837 | 0.1237 / 0.00166 | 0.9766 | 6.0526→2.7977 | 0.003716 | 14.2344 (0.145%) |

**Qwen3-4B**

| Policy | Prefill val_ppl | Prefill Top-1 | Decode MAE / Mean KL | Decode Top-1 | LoRA Loss | Traj. MAE | Post-LoRA val_ppl |
|--------|-----------------|---------------|----------------------|--------------|-----------|-----------|-------------------|
| B1_compile | 21.2220 | 1.0000 | – | – | 3.4775→2.0550 | 0.000000 | 9.6189 (0.000%) |
| **AK_gated** | **21.2220** | **1.0000** | 0.0509 / 0.00120 | **0.9922** | 3.4769→2.0484 | 0.002844 | 9.6157 (0.033%) |
| **AK_full**（LoRA 部署） | 21.1927 | 0.9844 | 0.0509 / 0.00120 | 0.9922 | 3.4775→2.0451 | **0.003103** | **9.6227 (0.040%)** |

**Llama-3.2-3B\***

| Policy | Prefill val_ppl | Prefill Top-1 | Decode MAE / Mean KL | Decode Top-1 | LoRA Loss | Traj. MAE | Post-LoRA val_ppl |
|--------|-----------------|---------------|----------------------|--------------|-----------|-----------|-------------------|
| B1_compile | 20.0830 | 1.0000 | – | – | 3.0082→1.8419 | 0.000000 | 11.0416 (0.000%) |
| **AK_gated** | **20.0830** | **1.0000** | 0.0209 / 0.00057 | **0.9922** | 3.0083→1.8427 | **0.000680** | **11.0497 (0.074%)** |
| AK_full | 20.0821 | 0.9877 | 0.0209 / 0.00057 | 0.9922 | 3.0084→1.8422 | 0.000771 | 11.0315 (−0.091% 文写 0.091%） |

文字补充：
- `AK_gated` prefill：**0.0000 PPL drift**，**1.0000** top-1，**0.000000** final-token KL（三模型）。
- `AK_full`：PPL 差 **0.0009 到 0.1834**；top-1 **98.37% 到 98.77%**。
- Decode：Gemma-4 **97.66%（125/128）**；Qwen3 与 Llama **99.22%（127/128）**；mean KL **≤ 0.00166**。
- LoRA traj MAE：**0.00068 到 0.00598** nats。
- Gemma-4 初始 PPL 高（chat-tuned on raw WikiText）：128-prompt **244.37**；LoRA eval subset **207.95**；100 steps 后降 **14.6×** 至 **14.21**。
- Figure 3(a)：S=512 peak HBM 降 **0.97 到 2.99 GiB**。

### 5.4 Table 5：完整 42-cell 孤立消融矩阵（节选关键数字）

条件：prefill/train `B=4,S=512`；decode_kv `B=4,S=1,KV=512`。补充：Qwen3 `B=8` decode_kv 达 **2.665×**；Gemma-4 `B=8` full training **−5.987 GiB**。

#### Prefill

| Model | Variant | Median (ms) | IQR | p95 | Tok/s | Peak HBM (GiB) | Speedup | ΔHBM |
|-------|---------|-------------|-----|-----|-------|----------------|---------|------|
| Gemma-4 | **B1 / AK_gated** | **18.902** | 0.446 | 19.314 | **108,352** | **12.533** | **1.000×** | **+0.000** |
| Gemma-4 | K1_rmsnorm (pruned) | 19.757 | 0.306 | 19.939 | 103,661 | 12.532 | 0.957× | −0.001 |
| Gemma-4 | NEG_tiled (pruned) | 19.239 | 0.460 | 19.530 | 106,451 | 12.529 | 0.982× | −0.004 |
| Qwen3-4B | **B1 / AK_gated** | **32.218** | 0.253 | 32.547 | **63,567** | **10.135** | **1.000×** | **+0.000** |
| Qwen3-4B | K1_rmsnorm (pruned) | 35.403 | 0.156 | 35.677 | 57,848 | 10.135 | 0.910× | +0.000 |
| Qwen3-4B | NEG_tiled (pruned) | 34.564 | 0.346 | 34.747 | 59,253 | 10.134 | 0.932× | −0.001 |
| Llama-3.2* | **B1 / AK_gated** | **24.964** | 0.587 | 25.318 | **82,037** | **8.293** | **1.000×** | **+0.000** |
| Llama-3.2* | K1_rmsnorm (pruned) | 24.251 | 0.448 | 24.513 | 84,451 | 8.341 | 1.029× | +0.048 |
| Llama-3.2* | NEG_tiled (pruned)† | 24.440 | 0.461 | 24.798 | 83,796 | 8.296 | 1.021×† | +0.003 |

† 表观加速来自 XLA co-scheduling，但硬件 HBM traffic **+25.0% 到 +76.2%**。

#### decode_kv

| Model | Variant | Median (ms) | IQR | p95 | Tok/s | Peak HBM | Speedup | ΔHBM |
|-------|---------|-------------|-----|-----|-------|----------|---------|------|
| Gemma-4 | B1 (+patch_cache) | 4.789 | 0.049 | 4.869 | 835.3 | 13.463 | 1.000× | +0.000 |
| Gemma-4 | NEG_tiled† | 4.720 | 0.036 | 4.799 | 847.5 | 13.463 | 1.015×† | −0.000 |
| Gemma-4 | **AK_gated (K1+K3+cache)** | **4.019** | **0.024** | 4.046 | **995.4** | **13.458** | **1.192×** | **−0.005** |
| Qwen3-4B | B1 (+patch_cache) | 11.521 | 0.139 | 14.593 | 347.2 | 9.465 | 1.000× | +0.000 |
| Qwen3-4B | NEG_tiled† | 10.859 | 0.264 | 11.133 | 368.3 | 9.459 | 1.061×† | −0.006 |
| Qwen3-4B | **AK_gated (K1+K3+cache)** | **6.421** | **0.039** | 6.457 | **622.9** | **9.455** | **1.794×** | **−0.010** |
| Llama-3.2* | B1_unpatched | 7.275 | 0.057 | 7.443 | 549.9 | 7.823 | 1.009× | −0.027 |
| Llama-3.2* | B1 (+patch_cache) | 7.341 | 0.071 | 7.381 | 544.9 | 7.850 | 1.000× | +0.000 |
| Llama-3.2* | K1+cache | 7.683 | 0.046 | 7.741 | 520.6 | 7.764 | 0.956× | −0.086 |
| Llama-3.2* | K3+cache | 5.000 | 0.047 | 5.052 | 799.9 | 7.846 | 1.468× | −0.004 |
| Llama-3.2* | NEG_tiled† | 7.107 | 0.025 | 7.138 | 562.8 | 7.819 | 1.033×† | −0.031 |
| Llama-3.2* | **AK_gated (K1+K3+cache)** | **4.590** | **0.025** | 4.622 | **871.4** | **7.787** | **1.599×** | **−0.063** |

#### train_lora

| Model | Variant | Median (ms) | IQR | p95 | Tok/s | Peak HBM | Speedup | ΔHBM |
|-------|---------|-------------|-----|-----|-------|----------|---------|------|
| Gemma-4 | B1 | 103.688 | 2.881 | 106.502 | 19,752 | 26.058 | 1.000× | +0.000 |
| Gemma-4 | K1 paired VJP | 107.878 | 0.714 | 109.816 | 18,985 | 26.066 | 0.961× | +0.008 |
| Gemma-4 | K1_fwd | 99.263 | 0.533 | 100.069 | 20,632 | 26.141 | 1.045× | +0.084 |
| Gemma-4 | K2_scan_ce (c=512) | 100.083 | 0.310 | 101.671 | 20,463 | 23.071 | 1.036× | −2.987 |
| Gemma-4 | NEG_tiled | 110.585 | 1.068 | 111.770 | 18,520 | 26.054 | 0.938× | −0.004 |
| Gemma-4 | AK_full (K1+K2+K4) | 100.835 | 0.652 | 101.760 | 20,310 | 23.079 | 1.028× | −2.978 |
| Gemma-4 | **AK_gated (K2+K4, K1 off)** | **103.506** | **0.193** | 104.112 | **19,786** | **23.071** | **1.002×** | **−2.987** |
| Qwen3-4B | B1 | 135.089 | 0.561 | 135.756 | 15,160 | 28.018 | 1.000× | +0.000 |
| Qwen3-4B | K1 paired VJP | 132.518 | 0.710 | 134.499 | 15,455 | 27.991 | 1.019× | −0.027 |
| Qwen3-4B | K1_fwd | 140.309 | 2.499 | 143.085 | 14,596 | 28.002 | 0.963× | −0.016 |
| Qwen3-4B | K2 (c=512) | 139.129 | 1.463 | 141.044 | 14,720 | 26.870 | 0.971× | −1.148 |
| Qwen3-4B | NEG_tiled | 148.513 | 1.399 | 150.104 | 13,790 | 28.019 | 0.910× | +0.001 |
| Qwen3-4B | **AK_full (K1+K2)** | **138.795** | **0.638** | 141.167 | **14,756** | **26.843** | **0.973×** | **−1.175** |
| Qwen3-4B | AK_gated (K2 only) | 137.429 | 1.117 | 139.881 | 14,902 | 26.870 | 0.983× | −1.148 |
| Llama-3.2* | B1 | 92.893 | 1.720 | 95.198 | 22,047 | 20.736 | 1.000× | +0.000 |
| Llama-3.2* | K1 paired | 93.120 | 0.632 | 93.757 | 21,993 | 20.753 | 0.998× | +0.017 |
| Llama-3.2* | K1_fwd | 91.715 | 0.249 | 92.268 | 22,330 | 20.740 | 1.013× | +0.003 |
| Llama-3.2* | K2 (c=512) | 96.663 | 0.173 | 98.007 | 21,187 | 19.771 | 0.961× | −0.965 |
| Llama-3.2* | NEG_tiled | 93.920 | 0.999 | 95.709 | 21,806 | 20.743 | 0.989× | +0.006 |
| Llama-3.2* | AK_full (K1+K2) | 102.678 | 0.647 | 103.430 | 19,946 | 19.788 | 0.905× | −0.949 |
| Llama-3.2* | **AK_gated (K2, K1 off)** | **94.917** | **2.198** | 97.604 | **21,577** | **19.771** | **0.979×** | **−0.965** |

关键消融发现数字：
- NEG_tiled LoRA：Gemma **0.938×（−6.2%）**；Qwen3 **0.910×（−9.0%）**；Llama **0.989×（−1.1%）**；Qwen3 prefill **0.932×（−6.8%）**。
- Qwen3 paired K1 比 K1_fwd 快 **5.9%**（132.52 vs 140.31 ms）。
- PLE 激活时（`B=2,S=512`）：K4 独立省 **−4.376 GiB**；K2+K4 head-frozen 省 **−5.871 GiB（−21.5%）**。
- Llama zero-shot：prefill 剪 mlp_gated（**53.89%** active, kOutput=True）与 rmsnorm（**0.04%**, `τ_tile=2.0×`）；decode 选 decode_sdpa（**46.44%** active, priority **65.1**）；优化后 decode_sdpa=**0.02%**。
- Llama AK_gated 训练比 AK_full 好 **+8.2%**（94.92 vs 102.68 ms）。
- Llama B1_unpatched vs B1_compile 差 **0.9%**（无 StaticSlidingWindowLayer Python-int）。

#### 超加性 VMEM（Figure 4b）

**Llama-3.2 decode_kv：**
- K1 alone：−0.342 ms（7.341→7.683，**0.956×**）
- K3 alone：−2.341 ms（→5.000，**1.468×**）
- K1+K3：**4.590 ms（1.599×）**；额外 −0.410 ms；超加性交互 **+0.752 ms**

**Gemma-4 stateless B=8,S=1 decode（无 KV）：**
- 4.277 → 4.216（K1）；3.399（K3）；3.202（K1+K3）；超加性 **+0.136 ms**；1D-weight staging 再至 **3.059 ms（1.398×）**

### 5.5 Table 6：N=6 平衡试验（96 subprocesses）

| Model | Regime | Candidate | B1 Med [IQR] | Cand Med [IQR] | Pair Med | Geomean [95% CI] | Wilcoxon 2-sided p | t-test p | ΔHBM |
|-------|--------|-----------|--------------|----------------|----------|------------------|--------------------|----------|------|
| Gemma-4 | prefill | K1 (pruned) | 19.10 [0.18] | 19.38 [0.29] | 0.971× | 0.977× [0.966,0.991] | 0.0625‡ | 2.33e-2 | −0.001 |
| Gemma-4 | prefill | NEG (pruned) | 19.10 [0.18] | 19.20 [0.11] | 0.993× | 0.991× [0.981,1.001] | 0.15625 | 1.75e-1 | −0.004 |
| Gemma-4 | decode_kv | **AK_gated** | 4.79 [0.10] | **3.95 [0.14]** | **1.206×** | **1.201× [1.149,1.247]** | **0.03125** | **4.82e-4** | +0.005 |
| Gemma-4 | train_lora | AK_full | 100.32 [4.37] | 101.22 [4.72] | 1.014× | 0.999× [0.949,1.046] | 0.84375 | 9.70e-1 | **−2.978** |
| Gemma-4 | train_lora | **AK_gated** | 100.32 [4.37] | 104.38 [5.20] | 0.941× | 0.967× [0.922,1.029] | 0.4375 | 3.37e-1 | **−2.987** |
| Qwen3-4B | prefill | K1 (pruned) | 32.26 [0.24] | 35.59 [0.10] | **0.907×** | **0.906× [0.902,0.910]** | **0.03125** | **2.16e-7** | +0.000 |
| Qwen3-4B | prefill | NEG (pruned) | 32.26 [0.24] | 34.39 [0.08] | **0.938×** | **0.938× [0.931,0.944]** | **0.03125** | **1.29e-5** | −0.001 |
| Qwen3-4B | decode_kv | **AK_gated** | 11.02 [0.21] | **6.08 [0.15]** | **1.822×** | **1.813× [1.764,1.854]** | **0.03125** | **8.36e-8** | −0.005 |
| Qwen3-4B | train_lora | **AK_full** | 138.60 [11.14] | 138.65 [3.71] | 1.000× | 1.002× [0.967,1.041] | 1.0000 | 9.04e-1 | **−1.175** |
| Qwen3-4B | train_lora | AK_gated (K2) | 138.60 [11.14] | 142.18 [13.29] | 0.964× | 0.973× [0.917,1.033] | 0.5625 | 4.46e-1 | **−1.148** |

‡ one-sided Wilcoxon p=0.03125。

LoRA：统计延迟打平 `p ∈ [0.4375, 1.0000]`；HBM：Gemma **−2.987 GiB（−11.5%）**；Qwen3 **−1.175 GiB（−4.2%）**；摘要写 **−1.18 到 −2.99 GiB**。

### 5.6 Section 6.5 硬件因果归因（7 条 3-step XProf 2.24.2 traces）

**NEG_tiled epilogue severance（prefill B=4,S=512）：**
- Gemma-4：+**6.018 ms**（35 GeGLU calls）；Llama：**+3.556 ms**（28 SwiGLU）
- loop fusion HBM traffic：Gemma **+25.0%（13.54→16.92 GB）**；Llama **+76.2%（7.14→12.58 GB）**
- Llama HBM Rd+Wr occupancy：**17.89% → 20.65%**（+1.34 GiB/step unattributed gate/up）
- Gemma residual reuse 失败：runtime heap **+1.98 GiB（10.85→12.83 GiB）**

**Llama-3.2 decode_kv（B1 → AK_gated）：**
- 移除全部 **28**/step `scaled_dot_product_cudnn_attention`：**6.302 → 0.000 ms**
- 移除全部 **85**/step pad：**1.346 ms / 5.62 GB → 0**
- 移除全部 **57**/step mask broadcast：**0.370 ms / 2.91 GB → 0**
- 代之以 **56**/step native XLA GQA；convolution fusion **8.140 → 7.995 ms**
- **57**/step（3-step 共 **171**）1D-weight Pallas RMSNorm 合计 **19.01 μs**（≈**0.111 μs**/call）
- active TensorCore XLA Ops：**17.312 → 9.194 ms（1.883×）**
- HBM roofline：**32.22%（1,106.2 GiB/s）→ 45.57%（1,564.3 GiB/s）**

**Llama-3.2 LoRA：**
- foreach AdamW.step：单 HLO 模块 **1.11 ms/step**
- K2 去掉 **501.0 MiB** forward logit + **1,002.0 MiB** fp32 backward softmax（**−0.97 GiB** heap）
- 代价：+**1.47%** 3-step span（**286.52 → 290.72 ms**）；+**4.81 TFLOP**；MXU busy **28.39% → 29.89%**

**优化后剩余瓶颈：**
1. weight-HBM-bound dense decode projections：**60.4%** of decode span
2. unfused PyTorch autograd `tt_jit_add` LoRA grad accum：**392** single-op launches/step，**25.8%** of training host span
3. inter-step decode host dispatch gaps：**30.5%** span；scan backward SparseCore copy-done：**9.8%** span

---

## 6. 局限性与部署可行性（论文自述）

### 6.1 四条范围边界（Limitations）

1. **单芯**：全部测量在 **单个 Cloud TPU v7x core**；Rule 1b 阈值（`s̄_f ≥ 0.045%`, `φ_f ≥ 4.0`）在 Gemma-4-E2B 与 Qwen3-4B 上校准，零样本验证于 **一个** held-out 族（Llama-3.2-3B）。
2. **StaticCache 而非服务运行时**：decode 针对 compiled Hugging Face **StaticCache**，非 paged continuous-batching（vLLM、SGLang）与 ragged block tables。
3. **Held-out 无 N=6**：Llama-3.2-3B-Instruct 完成了 parity、100-step LoRA、全部 **14** isolated ablations、XProf、zero-shot selector，但因 shared tpu7x nodepool scaled to zero **未做 N=6 AB/BA**。
4. **遥测局限**：模型级 XProf 省略 LLO register telemetry（不像 standalone k01）；XLA 对 opaque `tpu_custom_call` 记 zero FLOPs/bytes → 模型级 roofline 是 **conservative lower bounds**，需用硬件 HBM Rd+Wr 交叉校验。

### 6.2 Future Work（论文列出）

1. Weight-quantized decode projections（当前 dense decode GEMMs 占 Llama decode span **60.4%**；目标 INT8/INT4 Pallas GEMMs，`B≥16`）
2. Fused LoRA gradient accumulation（折叠 **392** 次/step `tt_jit_add`，占 **25.8%** host span；以及 SparseCore copy-done **9.8%**）
3. Cross-generation / multi-chip：验证 TPU **v5e / v6e**；multi-chip SPMD collectives
4. Ragged paged-attention serving：推广 K3 与边界门到 continuous-batching

### 6.3 部署可行性要点（从论文可直接推出的事实）

- 实现为自包含 Python 库 **`autokernel` v0.3.2**，针对 `torch_tpu`，**不修改** Hugging Face transformers 源码。
- 需要：`torch_tpu`、Pallas Mosaic、XProf traces、`torch.compile(backend="tpu")`。
- 策略可按 regime 自动切换：`AK_gated` vs `AK_full`；外层选择器阈值可零样本迁移（Llama 上未 retune）。
- 评估明确 **不** 覆盖 multi-chip collectives 与 paged continuous-batching servers。
- 数值与收敛：部署策略下 prefill bit-exact；decode greedy agreement ≥**97.66%**；LoRA traj MAE ≤**0.00598** nats。

---

## 7. 关键引语与定义

### 7.1 关键引语

1. 摘要/引言核心观察：
   > “a Pallas RMSNorm kernel that runs 1.14× faster in isolation slows down compiled prefill by up to 9% on Cloud TPU v7x”

2. 方法论原则：
   > “before synthesizing a faster kernel, the optimizer must decide whether crossing the custom-call boundary pays off at all.”

3. 结论：
   > “Isolated kernel micro-benchmarks measure the wrong objective for whole-graph XLA compilers.”
   >
   > “the decisive question is not whether a hand-tuned or synthesized Pallas kernel beats XLA in isolation, but whether its local speedup outweighs the epilogue severance and HBM tile-retiling overhead of crossing an opaque custom-call boundary.”

### 7.2 关键定义 / 术语

| 术语 | 定义（论文用法） |
|------|------------------|
| **Opaque custom-call wall** | Pallas/`jax_op` 降低为 `tpu_custom_call` 后，XLA 无法融合上游 MXU epilogue、无法检查算术强度、并在 tile layout 不一致时插入显式 copy/reshape |
| **HLO-boundary sign-reversal paradox** | 孤立加速在全图 compiled 路径上符号反转（快变慢） |
| **kOutput fusion** | XLA 把 elementwise epilogues 直接熔进 MXU convolution/dot 的 VREG/VMEM 输出流 |
| **kLoop fusion** | 无法挂接 MXU producer 的 reductions / pointwise（如 RMSNorm） |
| **T(8,128) vs T(16,128)** | XLA/VPU 的 8-sublane tile vs HBM-resident 2D Pallas 的 16-sublane 输出 |
| **Bi-level optimization** | 外层边界策略 `z` + 内层微架构 `θ*(z)`；全图 `T_step` 对 `z` **不可分**（边界代价依赖其他活跃 custom calls） |
| **AK_gated** | 剪掉 HBM-resident 上的 K1；decode 上共激活 K1+K3 |
| **AK_full** | 无条件启用 K1（Qwen3 LoRA 训练的 Algorithm 1 选择） |
| **K1** | 1D-weight FP32-staged paired Pallas RMSNorm（含 VJP） |
| **K2** | `jax.lax.scan` token/vocab-chunked linear cross-entropy |
| **K3** | FP32-score unpadded GQA decode attention backend |
| **K4** | Per-layer embedding freeze（PLE） |
| **NEG_tiled** | 2D VMEM-tiled gated-MLP VJP 负对照（隔离 epilogue severance） |
| **e1001** | `CompileTimeScopedVmemOom` |
| **Ridge point** | Roofline bf16 平衡点 **279.085 FLOP/byte** |
| **Ironwood** | Cloud TPU v7x 的产品名 |

### 7.3 四项贡献（论文自称）

1. Mechanistic characterization of the custom-call wall（MXU epilogue severance + HBM tile-layout retiling；零 spill 在 95% vector occupancy 时并非最优）
2. Bi-level boundary-aware optimization（确定性 outer HLO selector + K1–K4 + zero-graph-break guards）
3. Multi-family + zero-shot held-out validation（Gemma-4-E2B 4.6B / Qwen3-4B 4.0B / Llama-3.2-3B 3.2B；6/6 pairs；1.47× / 1.60×）
4. Statistical, parity, hardware attribution（42 ablations，96 trials，Tokamax 对比，128-prompt PPL，100-step LoRA；decode 1.21×–1.82×，`p=0.03125`；LoRA 1.0–3.0 GiB 节省）

---

*简报结束。写作 HTML 分析时请只引用本文数字，勿外推。*
