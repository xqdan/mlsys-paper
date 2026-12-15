# QiMeng-KernelAgent 论文事实摘要（分析笔记用）

> 来源：arXiv:2612.18369v1；仅收录论文明确陈述的事实。缺失项标注「论文未给出」。

---

## 1. 基本信息

- **标题**：QiMeng-KernelAgent: Closing the Feedback–Action Loop for High-Performance Kernel Generation
- **作者**：Wenyi Li¹˒², Shaohui Peng¹∗, Jiangwei Liu¹˒², Rulan Ai¹˒², Yuanbo Wen³, Pucheng Dang¹, Qi Guo³, Yunji Chen²˒³, Ling Li¹˒²∗
- **通讯作者**：Shaohui Peng, Ling Li（∗）
- **单位**：
  - ¹ Institute of Software, Chinese Academy of Sciences（中科院软件所）
  - ² University of Chinese Academy of Sciences（中国科学院大学）
  - ³ Institute of Computing Technology, Chinese Academy of Sciences（中科院计算所）
- **联系邮箱**：liwenyi2023@iscas.ac.cn, pengshaohui@iscas.ac.cn, liling@iscas.ac.cn
- **arXiv**：2612.18369v1 \[cs.DC\] **11 Dec 2026**
- **资助**：CAS Strategic Priority Research Program（XDA0700203, XDA0700200, XDA0700000）；NSFC 92364202

---

## 2. 问题：断裂的 feedback–action 闭环

### 现象与代价（Fig. 1(a)；DSA 案例）
- 现有 LLM kernel agents 能生成、校验并用 runtime/profiling 反馈优化，但性能优化 **token 密集** 且常远低于专家实践。
- DeepSeek Sparse Attention（DSA）单核约 **∼300 行**；优化该核可消耗至多 **41.57M tokens（∼$45）**。
- 其中 **44.1%** 的 token **未贡献最终 speedup**，表明大量无效探索。

### 为何 profiling 反馈难映射到动作（Fig. 1(b)(c)）
- 对 CudaForge 轨迹比较三种策略：direct sampling、LLM-only feedback、LLM + hardware feedback。
- Fig. 1(b)：LLM + Hardware Feedback 探索区域与另两策略 **大量重叠**，未形成持续推进的搜索前沿 → 硬件反馈改变个别候选，**不提供可靠优化方向**。
- 常见流程：执行 → 正确性校验 → 收集 runtime/硬件 profile → 回传 LLM 再改写；搜索空间随 \(n\) 个耦合决策、每决策 \(k\) 选择按 \(\Theta(k^n)\) 增长（Schoonhoven et al. 2022）。
- **闭环在两处断裂**：
  1. **Feedback ⇏ Cause**：同一 profiling 症状可来自多种耦合决策（例：低 occupancy 可来自 tile size / pipeline depth / register pressure / shared-memory / parallel mapping）。
  2. **Cause ⇏ Action**：即便提出似是而非原因，诊断也不指明改哪个程序决策、如何改、是否改善端到端性能。
- 结果：反馈主要用于 **评估候选**，而非导出针对性动作 → **黑盒试错**，冗余迭代与高 token 消耗。

### 关键洞察
- 需闭环：从硬件观测诊断瓶颈与原因，再导出改进动作。
- 需要统一 **hardware-execution space**，把代码映射到并行、数据移动与流水行为，并定量归因到具体设计决策。

---

## 3. 双层闭环：PlanDSL + 下层 lowering

### 总体（Fig. 1(d), Fig. 2；§3.1）
- **Upper Layer**：在 PlanDSL 上搜索算法与执行行为（Plan Agent + Perf Agent + FPA）。
- **Lower Layer**：将选定 PlanDSL **冻结** 后落地为经校验、优化的 CUDA（Tri-Gate Agent Harness）。

### PlanDSL 表示什么（§3.2；Table 1；Appendix Fig. 6）
- DSL，描述算法的 **hardware execution flow**。
- 暴露：**空间并行、数据复用、时间流水**；不指定 threads/warps/layouts/instructions/物理同步（留给 Lower）。
- 目标：**accelerator-independent hierarchy**。
- **Table 1 原语**：
  | Category | Primitives | Exposed Information |
  |---|---|---|
  | Partition | `blocks`, `tiles` | Task ownership, local tiling, reuse scope |
  | Control | `parallel`, `for`, `if` | Concurrency, traversal, static specialization |
  | Coord. | `async`, `wait` | Completion, dependency, overlap |
  | Memory | `load`, `store` | Traffic, memory scope, materialization |
  | Compute | `compute ... on unit` | Mathematical work, abstract compute unit |
- **六步硬件向词汇（Fig. 6）**：① 空间分配独立工作（`parallel blocks`）→ ② tile 遍历（`for ... tiles`）→ ③ 沿存储层次搬数（`load`）→ ④ 抽象计算单元执行（`compute on MatrixUnit/GeneralUnit`）→ ⑤ 重叠与同步（`async`/`wait`）→ ⑥ 回写卡可见内存（`store`）。
- 抽象层次：`Card → [Cluster] → Core`；存储：`GlobalMemory` / 可选 `ClusterMemory` / `CoreMemory` / `Registers`；计算：`GeneralUnit` 或 `MatrixUnit`。
- PlanDSL 文件：恰好一个 `plan`、≥1 具名 kernel body、恰好一个非空 `execution`；执行顺序确定性顺序；launch geometry 等在语言外。

### Formal Performance Analyzer（FPA）（§3.3；Eq. 1–2）
- 输入：算子 \(O\)、PlanDSL \(P_i\)、workload \(x\)、硬件 profile \(H\)。
- fail-closed 校验：未定义对象、不支持操作、不完整输出、非法 ownership、硬件约束违反等。
- 展开为事件图 \(E\) → 资源感知流水调度 \(S\) → \(\{L_k, C_k, S_k\}\) → 估计时间 \(\widehat{T}\)。
- \(\widehat{T}_k = \max\{L_k, C_k, S_k\}\)；程序总时间对 \(J\) 次 kernel 调用求和。
- 除标量估计外，报告 **source-linked structural facts**：并行度、execution waves、memory traffic、中间 materialization、资源利用率、pipeline bubbles → 归因到并行分解 / 数据复用 / 流水结构决策。
- FPA **不编译/不执行** 候选核；warp divergence、bank conflict、L2 reuse 等留给下层 NCU。

### Upper：反馈如何映射到动作（§3.4；Eq. 3；Algorithm 1）
- 链路：\(P_i \xrightarrow{\text{FPA}} F^P_i \xrightarrow{\text{Perf Agent}} r^P_i \xrightarrow{\text{Plan Agent}} P_{i+1}\)。
- Perf Agent 把主导瓶颈归到三维之一：**insufficient parallelism / ineffective data reuse / inefficient pipelining**。
- Plan Agent 在保持算子语义下修订对应 PlanDSL 决策。
- 预算耗尽后选 **目标 workload 上 modeled time 最低的合法程序** 为 Best PlanDSL。
- Upper 预算（Table 11 / Algorithm 1）：优化轮次 **20**；每轮候选尝试 **3**；收敛：连续 **3** 个合法候选相对历史最优改进 **&lt;2%**；near-tie band **1%**。

### Lower：PlanDSL-aligned CUDA realization（§3.5；Fig. 2；Tables 12–13）
- PlanDSL **全程冻结**；只改 CUDA 级实现细节。
- **Tri-Gate**：
  1. **Alignment**：Code Agent 生成 CUDA；Reviewer 检查是否保留计划的并行分解、dataflow、memory placement、同步、流水；不对齐则回退修改。
  2. **Correctness**：编译并对参考算子测数值；错误回传 Code Agent。
  3. **Performance**：benchmark + **NCU**；Profile Agent 分析；Optimizer 改 thread mapping / memory access / vectorization / instruction selection / resource usage，**不改 PlanDSL**。
- 仅对齐且正确的实现按实测 runtime 比较；最快者作为最终 CUDA。
- Lower 预算（Table 13）：Alignment/Correctness/NCU versions **3/10/10**；NCU executions **10**；Reviewer retries **2**；收敛 3/2%；wall-clock **5400 s**。

---

## 4. 系统架构组件与算法

### 组件（Fig. 2）
- **Upper**：Plan Agent、Perf Agent、PlanDSL、FPA（Event Graph + Pipeline Schedule + Modeled Time）。
- **Lower（Tri-Gate Agent Harness）**：Code Agent、Reviewer、Compile、Correctness Benchmark、NCU Profile、Profile Agent、Optimizer。
- 输入：operator contract + hardware description。

### 算法
- **Algorithm 1**：Compact FPA-feedback-driven Upper loop（\(R=20\), \(A=3\)；无效则 fail run；返回按加权 modeled time 最优合法程序）。
- Lower 流程（Eq. 12）：\(P^\star \xrightarrow{\text{Code Agent}} C_t \xrightarrow{\text{Alignment}} C^A_t \xrightarrow{\text{Correctness}} C^V_t \xrightarrow{\text{Timing/NCU}} F^C_t\)。

### 基座模型与预算（§5.2 Appendix）
- QiMeng-KernelAgent 全部 agents 基座：**GPT-5.5**；外部方法保留各自声明模型。
- Upper temperature **0.35**；每轮最多 3 次尝试。
- 输出 caps：generation/review **32,768**；schedule proposals **4,096**；case selection **512**。
- 无跨调用 token 上限；seed **42**；数值容差 **\(10^{-3}\)**；5 warm-up + 20 timed runs（torch.compile 额外 3 warm-up）。

---

## 5. 实验设置

### 硬件
- 主评测：**NVIDIA A800**、**NVIDIA H100**。
- 可移植性：**Cambricon MLU-590**（BANG C）。

### Benchmarks
- **FlashInferBench-10（FB-10）**：10 个定义、**426** 个 workload（完整 attached scope，不筛选）。
  - 含：DSA sparse attention、GDN decode/prefill、GQA paged decode/prefill、GQA ragged prefill、MLA paged decode/prefill、GEMM、RMSNorm（Table 14）。
- **KernelBench-10（KB-10）**：5 Level-1 + 3 Level-2 + 2 Level-3（Table 15）；float32 固定配置。
- 主文 Table 2：相对 **FlashInfer**（FlashInferBench）与 **torch.compile**（KernelBench）的几何平均；仅 valid tasks（无专家时用 PyTorch Eager）。
- 附录 Table 18/19：统一相对 **PyTorch Eager**。

### Baseline 五类（§4.1）
1. **专家库**：FlashInfer、torch.compile
2. **LLM-direct**：GPT-5.5、Claude Opus 4.8、GLM-5.2
3. **Official Harness**：Codex (GPT-5.5-xhigh)、OpenCode (GLM-5.2)、Claude Code (Opus 4.8)
4. **Kernel Agent**：KDA、AKO、CUDA-LLM、CUDAForge、AKG
5. **Evolve**：KSearch
- 所有方法同一 tasks/inputs/GPUs；agents 统一 **GPT-5.5** 为基座（文中称 All agents）；各方法按其自身 stopping criterion 跑至收敛。

### 稳定性（Table 17，5 次独立搜索）
- DSA：75.64× ± 5.49×（rel. std 7.3%）
- GQA ragged prefill：42.46× ± 3.12×（7.3%）
- RMSNorm：8.38× ± 0.85×（10.1%）
- GDN decode：702.13× ± 32.04×（4.6%）
- 相对标准差均 **≤10.1%**

---

## 6. 主要结果（精确数字）

### 相对专家库几何平均（Abstract；Table 2；§4.2）
| Method | A800 FlashInferBench | A800 KernelBench | H100 FlashInferBench | H100 KernelBench |
|---|---|---|---|---|
| GPT-5.5 | 2.34× | 0.70× | 0.77× | 0.79× |
| Claude-Opus-4.8 | 1.83× | 0.33× | 0.73× | 0.46× |
| GLM-5.2 | 1.68× | 0.25× | 1.20× | 0.62× |
| Codex (GPT-5.5-xhigh) | 3.01× | 1.11× | 1.18× | 0.96× |
| OpenCode (GLM-5.2) | 2.98× | 1.10× | 1.36× | 1.02× |
| ClaudeCode (Opus 4.8) | 2.20× | 0.91× | 0.64× | 0.48× |
| KDA | 3.14× | 1.16× | 1.67× | 0.89× |
| AKO | 3.83× | 1.15× | 1.09× | 0.95× |
| CUDA-LLM | 1.35× | 1.17× | 1.34× | 0.59× |
| CUDAForge | 1.94× | 0.34× | 1.30× | 0.41× |
| AKG | 2.13× | 0.86× | 1.18× | 0.72× |
| KSearch | 1.51× | 1.34× | 0.49× | 0.64× |
| **QiMeng-KernelAgent** | **5.24×** | **1.77×** | **4.40×** | **1.53×** |

- 相对 FlashInfer：**5.24×（A800）**、**4.40×（H100）**。
- 相对 torch.compile：**1.77×（A800）**、**1.53×（H100）**。
- 相对最强竞品改进：**1.37× / 1.32× / 2.64× / 1.50×**（对应 A800 FI / A800 KB / H100 FI / H100 KB；最强基线分别为 AKO 3.83×、KSearch 1.34×、KDA 1.67×、OpenCode 1.02×）。
- Abstract：相对专家库几何平均最高至 **5.24×**；相对最强 kernel agents 最高至 **2.64×**。

### KernelBench 分 Level vs PyTorch Eager（Table 3）
| Method | A800 L1/L2/L3 | H100 L1/L2/L3 |
|---|---|---|
| torch.compile | 1.36× / 1.37× / 1.28× | 1.57× / 1.72× / 1.29× |
| **QiMeng-KernelAgent** | **1.91× / 2.53× / 3.80×** | **1.77× / 2.46× / 4.74×** |

### Fig. 3：相对 FlashInfer 专家、分算子（Ours）
- **A800**：DSA 8.66×；GDN decode 3.34×；GQA paged prefill **13.3×**；GQA paged decode 3.28×；GQA ragged prefill 6.17×；MLA paged prefill 2.04×；MLA paged decode 1.89×；RMSNorm 1.73×。范围 **1.73×–13.3×**，每类专家支持算子均 **&gt;1×**。
- **H100**：DSA 7.63×；GDN decode 3.57×；GQA paged prefill **83.1×**；GQA paged decode 2.99×；GQA ragged prefill **55.2×**；MLA paged prefill 2.86×；MLA paged decode 3.78×；RMSNorm 1.03×。范围 **1.03×–83.1×**。

### Roofline（Fig. 4，A800 BF16）
- 文中标注 measured **1,767.3 GB/s | 249.1 TFLOP/s**；spec **2,039 GB/s | 311.9 TFLOP/s**。
- 称 Ours 比强 harness/kernel agents 更接近理想硬件天花板；PyTorch Eager 的 GEMM 调用 **cuBLAS**，但 Ours 在 GEMM 上仍更接近 ceiling。

### DSA token 效率（Fig. 5；Table 5；Abstract）
- Ours：**75.6×** speedup，**2.4M / 2.52M** tokens（Fig. 5 标注 Total **2.52M**；Table 5 Complete run **2.522M**）。
- 最强基线 AKO：**46.8×**，**20.84M** tokens。
- 相对最强基线：**token −87.9%**，speedup **1.62×**（75.6/46.8）。
- 其他基线（Fig. 5）：Codex 26.5× / 41.57M；KDA 26.8× / 7.28M；CUDA-LLM 27.6× / 2.73M；CUDAForge 32.2× / 1.86M；AKG 32.8× / 2.73M；KSearch 34.9× / 1.91M；FlashInfer Expert **8.73×**。
- 规划阶段首个 PlanDSL-aligned 实现约 **64×**；实现阶段 refinement 至 **75.6×**。
- Table 5 分解：Plan Agent 0.431M（17.10%）；Perf Agent 0.365M（14.47%）；Implementation 1.726M（68.43%），其中 Stage 3 NCU **1.320M（52.35%）**。

### 附录 per-task vs Eager 摘录（Table 18，Ours）
- A800 DSA **75.64×**；H100 DSA **91.85×**；A800 GQA paged prefill **2051.19×**；H100 GQA paged prefill **3607.68×**；A800 RMSNorm **8.14×**；H100 RMSNorm **8.55×**；A800 GEMM **0.90×**；H100 GEMM **1.05×**（相对 Eager，非 FlashInfer）。

### Success / Correctness（Table 4 Correct (%)）
- Full system：**100.00%**
- PlanDSL + LLM feedback：**90.00%**
- NL plan：**90.00%**
- Direct LLM：**0.00%**
- Codex harness：**70.00%**

---

## 7. Ablations

### Table 4（FlashInferBench，A800；GM vs FlashInfer）
| # | Plan | Feedback | Lower | Correct (%) | GM |
|---|---|---|---|---|---|
| 1 | PlanDSL | FPA | Ours Harness | 100.00 | **5.24×** |
| 2 | PlanDSL | LLM | Ours Harness | 90.00 | 2.92× |
| 3 | NL Plan | LLM | Ours Harness | 90.00 | 2.60× |
| 4 | PlanDSL | FPA | Direct LLM | 0.00 | N/A |
| 5 | PlanDSL | FPA | Codex | 70.00 | 0.47× |

要点：去掉 FPA（Row2）GM 降至 2.92×；换 NL plan（Row3）至 2.60×；无一致性约束的 Direct LLM 正确率 0%；Codex 正确率升至 70% 但 GM 仅 0.47×。

### FPA 排序 fidelity（§4.3）
- 39 个语义保持 plan-selection 变体：Spearman **ρ=0.9978**，Kendall **τ_b=0.9801**，pairwise ranking accuracy **99.31%**。
- 全部 72 family-normalized cases：ρ=**0.9739**，pair accuracy **95.04%**；CUDA-Event 交叉验证 ρ=**0.9977**。

### Lower-layer agent ablation（Table 34，FB-10 A800，PlanDSL 固定）
| Alignment Reviewer | Profile Agent | GeoMean vs FlashInfer |
|---|---|---|
| ✓ | ✓ | **5.24×** |
| – | ✓ | 1.36× |
| ✓ | – | 4.13× |

- 去掉 Alignment Reviewer：5.24× → **1.36×**。
- 去掉 Profile Agent：仍保留 **4.13×**。

### DSA 无门控 lowering（Table 33 语境）
- Ungated Codex：23/23 正确，**3.54×**（单 SIMT，无 Tensor Core 路径）。
- Ours：**75.64×**。

---

## 8. Limitations / Future Work

- **无独立 Limitations 小节**。
- **Future Work（§5）**明确两点：
  1. 扩展到 **AMD GPUs** 与 **TPUs**（需架构特定 analyzer 与 lowering backends）。
  2. 允许从实现层回传到计划层的 **controlled cross-level feedback**。
- 附录/正文隐含限制：
  - 评测为 FlashInferBench / KernelBench 的 **固定代表性子集**（资源有限；Appendix 给 exact tasks）。
  - FPA 不建模部分实现级效应（warp divergence、bank conflicts、L2 reuse）——留给 NCU。
  - 无 Alignment 时易退化为更慢的简单 CUDA；Direct LLM 难以可靠落地高阶计划。

---

## 9. Related Work（§2）

### Feedback-guided kernel optimization
- CudaForge（Nsight Compute 等反馈迭代改 CUDA）
- PRAGMA（profiling 语义 + 验证 + 优化历史）
- KernelPro（semantic micro-profiling + domain-adapted MCTS）
- CUDA-LLM（经验正确性/延迟 + feature search/RL）
- CUDA Agent（数据合成、skill-augmented env、agentic RL）
- KDA、AKO（agent 工作流）
- 论文评述：多把反馈直接用于 **代码候选或搜索状态**，未显式分离结构计划修订与低层实现。

### Plan-guided search / execution representations
- K-Search（world model 共进化）
- QiMeng-GEMM（自适应 meta-prompts + 技术组合搜索）
- EGG（算法结构 vs 硬件调优分离）
- AKG Kernel Agent（Unified Sketch：Designer + multi-backend Coder）
- QiMeng-TensorOp（原语级算子 + LLM-assisted MCTS）
- QiMeng-Kernel（macro-thinking micro-coding）
- CuBridge（参考引导重建）
- ARGUS（编译器检查的 data-flow invariants）
- QiMeng-Attention（中间语言描述 attention 数据移动与张量计算）
- 本文定位：PlanDSL 作为结构评估、计划修订与约束实现的共享表示。

---

## 10. Code / Open Source

- **论文未给出** QiMeng-KernelAgent 自身代码仓库、开源协议或 artifact URL。
- 参考文献中出现他人仓库链接（如 KDA：`https://github.com/mit-han-lab/kernel-design-agents`；AKO 技术报告页），**非本文代码发布声明**。

---

## 11. 硬件可移植性（Ascend / NPU？）

- **Ascend / 华为 NPU：论文未给出**（全文无 Ascend/NPU 字样）。
- **已实证**：Cambricon **MLU-590**，PlanDSL→**BANG C**（§4.4；Table 6；Table 35）。
  - Table 6（按 family GM vs MLU PyTorch）：GPT-5.5 overall **5.74×**；Ours **23.77×**。
    - Ours：GQA 13.98×；MLA 33.01×；DSA 12.25×；GDN 102.47×；GEMM 0.67×；RMSNorm 3.41×。
  - Table 35（426 workloads overall）：Direct LLM **5.74×**；Ours **23.77×**；Ours/Direct **4.14×**。
- **抽象映射表（Table 7）**列了 NVIDIA GPU、**Google TPU**、Cambricon MLU——TPU 为抽象映射示例；**主实现与评测目标为 A800/H100**；TPU/AMD 列为 Future Work，**非已跑通实验结果**。

---

## 图表速查

| 编号 | 内容 |
|---|---|
| Fig. 1 | Token 效率 / 搜索动态 / 现有闭环断裂 / Ours |
| Fig. 2 | 双层架构总览 |
| Fig. 3 | 分算子 vs FlashInfer（A800/H100） |
| Fig. 4 | A800 BF16 roofline |
| Fig. 5 | DSA token–speedup 轨迹 |
| Fig. 6 | 硬件抽象与 PlanDSL 六步 |
| Table 1 | PlanDSL 原语 |
| Table 2 | 主结果 GM vs FlashInfer / torch.compile |
| Table 3 | KB Levels vs Eager |
| Table 4 | 主消融 |
| Table 5 | DSA token 分解 |
| Table 6 / 35 | MLU-590 可移植性 |
| Table 7 | 抽象→GPU/TPU/MLU 映射 |
| Table 11–13 / Alg.1 | Upper/Lower 预算与算法 |
| Table 14–15 | FB-10 / KB-10 任务清单 |
| Table 17 | 搜索稳定性 |
| Table 18–19 | 附录完整 per-task |
| Table 34 | Lower agent 消融 |
