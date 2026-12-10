# NUMA 编程模型条目清单（dataflow 芯片与 3D DRAM 芯片）

截至 2026-12-08（Asia/Shanghai）。论文条目只写发表年份；博客写页面上的发布日期，查不到就标「日期未核实」。用于持续追加，不必先改综述页。摘要中的事实与数字都来自已打开的公开来源，未核实的数字不写。按范围，不收多 die / chiplet GPU、CPU–GPU 统一内存、Grace Hopper、CXL、NVSHMEM，也不记录与它们对比的数字。

## 论文：dataflow 芯片

- **2017** · 论文 · 空间架构 · Plasticine: A Reconfigurable Architecture for Parallel Patterns（ISCA 2017）
  由 Pattern Compute Unit 和 Pattern Memory Unit 组成的空间可重构架构，是 SambaNova PCU / PMU 的前身。
  https://doi.org/10.1145/3079856.3080256

- **2019** · 论文 · 多 chiplet 加速器 · Simba: Scaling Deep-Learning Inference with Multi-Chip-Module-Based Architecture（MICRO 2019）
  36 个 chiplet 的 MCM 推理原型；用三种改善数据局部性的 tiling 优化降低跨 chiplet 通信开销，相比基线映射最多快 16%。
  https://doi.org/10.1145/3352460.3358302

- **2019** · 论文 · IPU 实测 · Dissecting the Graphcore IPU Architecture via Microbenchmarking
  GC2：1216 tile × 256 KiB；本地 SRAM 6 周期；同芯片 tile 间最小延迟 37–98 ns，视位置而定；负载下每 tile 6.3 GB/s；距离对带宽影响可忽略。
  https://arxiv.org/abs/1912.03413

- **2020** · 论文 · 静态排程 · Think Fast: A Tensor Streaming Processor (TSP) for Accelerating Deep Learning Workloads（ISCA 2020）
  按功能切片组织，没有仲裁和缓存，切片之间以生产者 / 消费者的流交互，由编译器精确排程。本次只读了摘要和二手解读。
  https://doi.org/10.1109/ISCA45697.2020.00023

- **2020** · 论文 · 晶圆级 · Fast Stencil-Code Computation on a Wafer-Scale Processor（SC 2020）
  在 Cerebras 晶圆上做模板计算，0.86 PF。
  https://doi.org/10.1109/SC41405.2020.00062

- **2022** · 论文 · 全局内存 · A Software-Defined Tensor Streaming Multiprocessor for Large-Scale Machine Learning（ISCA 2022）
  多 TSP 组成「逻辑共享、物理分布」的全局内存：每颗 220 MiB，最多 10,440 颗，合计超过 2 TB，访问不超过 3 µs；网络是软件调度的 Dragonfly。
  https://doi.org/10.1145/3470496.3527405

- **2022** · 论文 · Dojo · DOJO: The Microarchitecture of Tesla's Exa-Scale Computer（Hot Chips 34）
  每核 1.25 MB 软件管理 SRAM，没有虚拟内存，从系统内存取数靠 DMA；HBM 由接口处理器提供。数字见 Chips and Cheese 条目。
  https://doi.org/10.1109/HCS55958.2022.9895534

- **2023** · 论文 · 晶圆级 · Cerebras Architecture Deep Dive: First Look Inside the Hardware/Software Co-Design for Deep Learning（IEEE Micro）
  WSE 软硬件协同概述。
  https://doi.org/10.1109/MM.2023.3256384

- **2024** · 论文 · 分层内存 · SambaNova SN40L: Scaling the AI Memory Wall with Dataflow and Composition of Experts（MICRO 2024）
  每 socket 1040 PCU 与 1040 PMU（520 MiB SRAM），64 GiB HBM，最多 1.5 TiB DDR。张量默认放 HBM，编译器按时间局部性溢出到 DDR，并静态分析生命周期回收空间；CoE 运行时把模型从 DDR 拷到 HBM 来「激活」，按 LRU 淘汰。
  https://arxiv.org/abs/2405.07518

- **2024** · 论文 · 编译器 · Scaling Deep Learning Computation over the Inter-Core Connected Intelligence Processor with T10（SOSP 2024）
  IPU Mk2 上把分布式 SRAM 当虚拟全局内存（VGM）时，核间访问占 50–74% 的时间；rTensor 加 compute-shift 把它降到 8–43%，比 Roller 最多快 3.3 倍，平均 1.69 倍。仓库笔记：arch/dataflow/T10_论文分析.html。
  https://arxiv.org/abs/2408.04808

- **2025** · 论文 · 晶圆级 · WaferLLM: Large Language Model Inference at Wafer Scale（OSDI 2025）
  提出 PLMR 设备模型。mesh 最坏延迟为 α(Nw+Nh)+βr，本地与远端可差约 1000 倍；WSE-2 每核最多 2^5 条路由。MeshGEMM 比 SUMMA 和 Cannon 快 2–3 倍，MeshGEMV 比 Cerebras GEMV 快 4–8 倍；KV 平移使可生成长度达到拼接方式的 360 和 385 倍。与 T10 做法相比，平均快 160 倍（短输出）和 36 倍（长输出）。
  https://arxiv.org/abs/2502.04563

- **2026** · 论文 · Tenstorrent 实测 · Real-Time AI Acceleration on a 2D Spatial Dataflow Architecture
  Blackhole p150a：140 Tensix，24 个 DRAM core，32 GiB GDDR6 分 8 个分区；没有张量缓存，所有搬运都是显式的。4 KiB DRAM 读的典型值在 750 周期以下，约每 1 ms 出现一次尖峰，最高 1363 周期。
  https://arxiv.org/abs/2611.31556

## 论文：3D DRAM 芯片与近存局部性

- **2015** · 论文 · 近 vault · A Scalable Processing-in-Memory Accelerator for Parallel Graph Processing（Tesseract，ISCA 2015）
  3D 堆叠内存上的可编程图处理 PIM，包含「内存分区之间的高效通信方法」和配套编程接口；平均快 10 倍，能耗降低 87%。
  https://doi.org/10.1145/2749469.2750386

- **2016** · 论文 · 近 vault · Neurocube（ISCA 2016）
  在 HMC 各 vault 的逻辑层上放 PE 簇，用 2D mesh 互连。
  https://doi.org/10.1109/ISCA.2016.41

- **2016** · 论文 · 页放置 · Transparent Offloading and Mapping (TOM)（ISCA 2016）
  编译器挑出要卸载的代码，软硬件协同预测它会访问哪些页，并把这些页放到离代码最近的内存栈上。仓库笔记：arch/TOM_论文分析.html。
  https://doi.org/10.1109/ISCA.2016.27

- **2017** · 论文 · 3D 内存 NN 加速 · TETRIS（ASPLOS 2017）
  把部分计算移到 DRAM bank 附近，用混合切分把计算并行到多个加速器上；性能 4.1 倍，能效 1.5 倍。
  https://doi.org/10.1145/3037697.3037702

- **2022** · 论文 · 混合键合 · 184QPS/W 64Mb/mm² 3D Logic-to-DRAM Hybrid Bonding with Process-Near-Memory Engine for Recommendation System（ISSCC 2022，阿里达摩院）
  基于 SeDRAM。节点簇数据流：计算子轮与通信子轮交替进行，簇之间循环交换数据（据 EEPW 解读）。
  https://doi.org/10.1109/ISSCC42614.2022.9731694

- **2022** · 论文 · 纯 PIM（边界）· Benchmarking a New Paradigm: Experimental Analysis and Characterization of a Real Processing-in-Memory System（PrIM，IEEE Access）
  在 640 和 2,556 个 DPU 的 UPMEM 真实系统上做刻画。属于 arch/pim 范围，这里只作边界参考。
  https://doi.org/10.1109/ACCESS.2022.3174101

- **2024** · 论文 · 跨 bank · NDPBridge: Enabling Cross-Bank Coordination in Near-DRAM-Bank Processing Architectures（ISCA 2024）
  近 bank NDP 因物理隔离无法直接跨 bank 通信；沿 DRAM 层次加硬件桥转发消息，并做分层的、感知数据搬运的负载均衡；提速 2.23–2.98 倍。
  https://doi.org/10.1109/ISCA59077.2024.00052

- **2024** · 论文 · HBM 逻辑 die · Duplex（MICRO 2024）
  同一设备内用 xPU 处理高算术强度的层，用 Logic-PIM 处理 MoE 和注意力这类低算术强度的层，按每层算术强度选择执行单元。
  https://doi.org/10.1109/MICRO61859.2024.00105

- **2025** · 论文 · 混合键合 · H2-LLM: Hardware-Dataflow Co-Exploration for Heterogeneous Hybrid-Bonding-based Low-Batch LLM Inference（ISCA 2025）
  集中式计算加混合键合 NMP 通道，提出以数据为中心的数据流抽象并做设计空间探索；相对 in-die NMP 快 2.72 倍，能效高 1.48 倍。
  https://doi.org/10.1145/3695053.3731008

- **2025** · 论文 · 混合键合 · Near-Memory LLM Inference Processor based on 3D DRAM-to-logic Hybrid Bonding（DAC 2025）
  用集中式控制器加双 I/O，代替每通道一个控制器的分布式方案。
  https://doi.org/10.1109/DAC63849.2025.11132870

- **2025** · 论文 · 单片 3D DRAM · Stratum: System-Hardware Co-Design with Tiered Monolithic 3D-Stackable DRAM for Efficient MoE Serving（MICRO 2025）
  按字线层定义 8 个时序层，最快一层比最慢一层快 1.6 倍；热专家放快层，不参与 NMP 的数据放最慢层。Mixtral、OLMoE、Llama-4 的热专家命中率分别为 31.6%、48.5%、68.9%。
  https://arxiv.org/abs/2510.05245

- **2026** · 论文 · 3D DRAM NUMA · A Full-Stack Performance Evaluation Infrastructure for 3D-DRAM-based LLM Accelerators（ATLAS，MICRO 2026）
  每个核直接访问垂直对齐的 bank 分区，核间通信「处于 NUMA 抽象之下」；计算 SPMD，通信 MPMD。测试芯片每核 16 个通道、5 GB、1 TB/s，全芯片 16 TB/s，mesh NoC 链路 128 B；仿真误差 8.57%，相关度 97.26–99.96%。仓库笔记：arch/ATLAS_论文分析.html。
  https://arxiv.org/abs/2604.08044

- **2026** · 论文 · 3D DRAM 服务 · Hardware-Software Co-design for 3D-DRAM-based LLM Serving Accelerator（Helios）
  针对 NMP PE 之间「分布式、非均匀的内存抽象」设计 PE 内执行流程与 PE 间通信原语；PE 阵列取 4×4；空间感知的 KV 块分配，偶数 mesh 用两棵对称的最小深度树。
  https://arxiv.org/abs/2603.04797

- **2026** · 论文 · 3D AI 芯片 DSE · Exploring the Efficiency of 3D-Stacked AI Chip Architecture for LLM Inference with VOXEL（MICRO 2026）
  计算范式之间最多差 1.84 倍，compute-shift 最好；行缓冲冲突最多占 43.35% 的时间；感知软件的张量到 bank 放置平均减少 80.68% 的冲突开销；1024 核芯片按 8 核一组同步访存，最多提升 58%，平均 42%。仓库笔记：arch/VOXEL_论文分析.html。
  https://arxiv.org/abs/2604.26821

- **2026** · 论文 · 3D DRAM 实测 · Early Silicon of Raptor: The First 3D-DRAM Accelerator for Generative Inference（ISCA 2026，d-Matrix）
  stream-blocking 把 KV 流映射到可配置的 3D DRAM 通道；摘要称每卡最高约 100 TB/s。仓库笔记：arch/Raptor_论文分析.html。
  https://doi.org/10.1109/ISCA66397.2026.00183

- **2026** · 论文 · 资源孤岛 · SiloBreaker: Breaking the Resource Silo in Hybrid Bonding via Architecture-Scheduling Co-Design（IEEE TCAD）
  每个逻辑 bank 只能高效访问本地 DRAM bank，远端走带宽更低的 NoC。方案包括方向自适应路由器、避免跨 bank 共享 KV 的 head 协调器和感知通信的映射器；相对 H2-LLM 快 1.45 倍。
  https://doi.org/10.1109/TCAD.2026.3737060

- **2026** · 论文 · NoC 瓶颈 · HiBand（DAC 2026）
  混合键合把 DRAM 带宽抬上去后，瓶颈转移到 NoC；分组 TP 把通信限制在短距离，可重构 NoC 有 4 种模式；比此前的 HB-DRAM NMP 快 1.67 倍。
  https://doi.org/10.1145/3770743.3803944

- **日期未核实** · 论文（中文期刊）· 混合键合 · 基于混合键合架构的大模型局部性感知解码加速器（计算机研究与发展）
  面向边缘场景，集成负载均衡和基于预测的预取，以适配混合键合 3D DRAM 的结构；吞吐约为 LAD-HBM 的 21.5–23.7 倍。
  https://crad.ict.ac.cn/article/doi/10.7544/issn1000-1239.202550301?viewType=HTML

## 官方文档与厂商资料

- **日期未核实** · 文档 · Cerebras · Computing with Cerebras（SDK）
  每个 PE 有自己的内存、程序计数器和代码，与邻居之间靠 32 位 wavelet 通信。
  https://sdk.cerebras.ai/computing-with-cerebras

- **日期未核实** · 文档 · Cerebras · 架构说明（Cerebras Labs）
  PE 有 48 KB 主存（代码、数据、栈，由编译器布局）和 256 字数据缓存；路由器 24 种颜色，每种颜色有 4 个 wavelet 的缓冲。
  https://labs.cerebras.ai/reference/architecture/

- **日期未核实** · 文档 · Cerebras · CSL 语言附录
  `@set_rectangle`、`@set_tile_code`、`@set_color_config` 等布局与路由内建函数。
  https://sdk.cerebras.ai/csl/language/appendix

- **日期未核实** · 文档 · Cerebras · Wafer-Scale Cluster（训练文档 rel-2.5.0）
  weight streaming：MemoryX 存权重，SwarmX 广播权重、归约梯度。
  https://training-docs.cerebras.ai/rel-2.5.0/concepts/cerebras-wafer-scale-cluster

- **2024-03-13** · 新闻稿 · Cerebras · WSE-3
  90 万核，44 GB 片上 SRAM，125 PF；外部内存可选 1.5 TB、12 TB 或 1.2 PB。
  https://www.cerebras.ai/press-release/cerebras-announces-third-generation-wafer-scale-engine

- **2026-10-22** · 官方博客 · Cerebras · How we deploy Trillion-parameter frontier models on Cerebras
  按层流水铺到多块 44 GB 的晶圆上，Kimi K3 用 59 块；晶圆之间只传激活，走以太网 RDMA，每跳约 2 µs。
  https://www.cerebras.ai/blog/how-we-deploy-trillion-parameter-frontier-models-on-cerebras

- **日期未核实** · 文档（Wayback 存档）· Graphcore · IPU Programmer's Guide: About the IPU
  每个 tile 有不相交的地址空间，load/store 只能访问本 tile；外部 DRAM 称 Streaming Memory，只能通过显式 copy 访问；执行模型为 BSP。
  https://web.archive.org/web/2023/https://docs.graphcore.ai/projects/ipu-programmers-guide/en/latest/about_ipu.html

- **日期未核实** · 文档 · Tenstorrent · Memory from a kernel developer's perspective（TT-Metalium）
  NoC 地址为 (x, y, local_addr)；访问 DRAM 或远端 L1 用 `noc_async_read/write` 加 barrier；interleaved 与 sharded buffer；Wormhole 有 6 个 DRAM 控制器，各接 2 GB。
  https://docs.tenstorrent.com/tt-metal/latest/tt-metalium/tt_metal/advanced_topics/memory_for_kernel_developers.html

- **日期未核实** · 文档 · Tenstorrent · tt-isa-documentation: Wormhole NoC
  每跳 9 个周期，NIU 约 5 个周期，flit 宽 256 位。
  https://github.com/tenstorrent/tt-isa-documentation/blob/main/WormholeB0/NoC/README.md

- **2025-03-07** · 官方博客 · Groq · What is a Language Processing Unit?
  片上 SRAM 带宽超过 80 TB/s。
  https://groq.com/blog/the-groq-lpu-explained

- **2025-08-25** · 官方博客 · d-Matrix · Blazing the Trail Toward More Scalable, Affordable AI with 3DIMC
  第一颗 3DIMC 硅片 Pavehawk 已在实验室运行；目标是比 HBM4 高 10 倍带宽、10 倍能效。
  https://www.d-matrix.ai/scaling-ai-inference-with-3dimc/

- **2023-07-03** · 厂商新闻 · 紫光国芯 · VLSI 2023 多层阵列 SeDRAM
  每 Gbit 2048 个数据接口，单接口 541 Mbps，135 GBps/Gbit，0.66 pJ/bit。
  https://www.unisemicon.com/index.php?a=show&c=index&catid=24&id=139&m=content

- **2025-07-26** · 厂商新闻 · 紫光国芯 · 第四代 SeDRAM 亮相 WAIC 2025
  访存带宽「每秒高达数十 TB」，容量「高达数十 GB」，已支持近 40 款芯片的研发与量产。属厂商口径。
  https://www.unisemicon.com/index.php?a=show&c=index&catid=24&id=186&m=content

## 个人博客、社区与第三方分析

- **2022-09-01** · 第三方分析 · Dojo · Chips and Cheese: Hot Chips 34 – Tesla's Dojo Microarchitecture
  每核 1.25 MB SRAM，5 个 512 位端口；SRAM 地址 21 位；25 颗芯片的 tile 配 160 GB HBM，每个 die 边 900 GB/s；每 die 354 核。
  https://chipsandcheese.com/p/hot-chips-34-teslas-dojo-microarchitecture

- **2021-12-03** · 媒体 · 达摩院 SeDRAM 芯片 · IT之家
  全球首款基于 DRAM 的 3D 键合堆叠存算一体芯片；特定 AI 场景中性能提升 10 倍以上，能效比最高提升 300 倍。
  https://www.ithome.com/0/590/275.htm

- **2021-12-14** · 中文解读 · 达摩院 SeDRAM 芯片 · 陈巍（电子产品世界专栏）
  混合键合 3 µm 间距，110,000 个/mm²，片上内存带宽 37.5 GB/s/mm²；节点簇数据流分计算子轮与通信子轮。
  https://www.eepw.com.cn/zhuanlan/202112/208040.html

- **日期未核实** · 个人博客 · Groq · Abhinav Upadhyay（codingconfessions）：Groq LPU design
  编程可见状态：320 lane，144 个指令队列，每 lane 64 个逻辑流（东西各 32），220 MiB 全局共享 SRAM；多 TSP 用硬件对齐计数器同步。
  https://blog.codingconfessions.com/p/groq-lpu-design

- **日期未核实** · 微信公众号 · Groq · 新智元：揭开 Groq LPU 神秘面纱（上一条的中文编译）
  https://mp.weixin.qq.com/s/9rcXl4qbLeyNT62rBP_JYg

- **2024-07-24** · 社区 · Tenstorrent · saturn（1nfinite）：深入 TT-Metal：自定义 Kernel 与跨核数据传输同步
  64 位 noc_addr 的高 32 位是 NoC 坐标、低 32 位是 L1 或 DRAM 地址；Grayskull 120 个 Tensix、8 个 DRAM bank 各有 NoC 坐标，逻辑坐标需转换成 NoC 坐标；TT-BUDA 用 NoC overlay 配置，TT-Metal 由 kernel 手写 NoC 调用。
  https://1nfinite.ai/t/tt-metal-kernel/118

- **2024-09-06** · 个人博客 · Tenstorrent · corsix：Wormhole part 1
  10×12 网格，D tile 6×3，T tile 80 个（n150s 可用 72，n300s 可用 64）；torus；延迟敏感工作宜放在紧挨 D tile 的 T tile 上。
  https://www.corsix.org/content/tt-wh-part1

- **日期未核实** · 个人博客 · Tenstorrent · corsix：Wormhole part 3
  往返延迟实测 90、108、198 周期，随距离增长。
  https://www.corsix.org/content/tt-wh-part3

- **2025-07-09** · 个人博客（作者自述）· WaferLLM · Chivier：WaferLLM：分布式 AI 系统的循环与突破
  WaferLLM 作者之一的长文回顾；模拟器、WSE-2 代码和文档全部开源（github.com/MeshInfra/WaferLLM）。
  https://blog.chivier.site/2025-07-09/2025/WaferLLM%EF%BC%9A%E5%88%86%E5%B8%83%E5%BC%8F-AI-%E7%B3%BB%E7%BB%9F%E7%9A%84%E5%BE%AA%E7%8E%AF%E4%B8%8E%E7%AA%81%E7%A0%B4/

- **2026-08-14** · 个人博客 · WaferLLM · 谭邵杰：WaferLLM Co-Design
  把 PLMR 整理成「硬件事实 → 对软件的要求 → 常见失配」的检查表。
  https://shaojiemike.top/0-hardwaresoftwarecodesign/2026/08/14/WaferLLM-CoDesign/

- **2026-09-04** · 个人博客 · Groq · 平昊阳：Groq LPU 完全拆解（一）
  MEM 分东西两半；88 个 SRAM bank 约 55 TiB/s，SRF 约 20 TiB/s；725 mm²、14 nm。博客转引论文数据，未读原 PDF 核对。
  https://pinghaoyang.com.cn/articles/insights/posts/groq-lpu-tsp-part-1/

- **日期未核实（2026-09 之后）** · 第三方分析 · Raptor · Counterpoint Research：The $Trillion Bottleneck: Memory Wall :: d-Matrix Raptor
  TSMC N4 逻辑 die 以 36 µm 间距面对面键合到定制 DRAM die（微凸点，不是混合键合）；每加速器 32 GB，超过 100 TB/s，0.37 pJ/bit。
  https://counterpointresearch.com/en/insights/the-trillion-bottleneck-dmatrix-hbm-dram-ai-blog

## 开源与工程实践

- **日期未核实** · 开源 · WaferLLM · MeshInfra/WaferLLM
  WaferLLM 的模拟器与 WSE-2 实现。
  https://github.com/MeshInfra/WaferLLM

- **日期未核实** · 开源 · Tenstorrent · METALIUM_GUIDE.md
  TT-Metalium 编程指南。
  https://github.com/tenstorrent/tt-metal/blob/main/METALIUM_GUIDE.md
