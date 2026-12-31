# AI 芯片 / GPU 片上网络（NoC）条目清单

截至 2026-12-21（Asia/Shanghai）。用于持续追加，不必先改综述页。本清单只收与**片上网络**直接相关的材料；片间 / 机柜级互联（NVLink、NVSwitch、UALink、TPU ICI、NeuronLink、Cerebras SwarmX、Dojo 的 Tile 间与 Z-plane 等）仅在条目里作界限说明，不作为主体。

摘要中的事实与数字均来自已打开的公开源（论文摘要或正文、官方文档、Hot Chips 报道、公司技术文），并标明出处。未核实的数字不写。

- **2019-06** · 论文 · 背景 · Eyeriss v2: A Flexible Accelerator for Emerging Deep Neural Networks on Mobile Devices（IEEE JETCAS / arXiv:1807.07928）
  Chen、Yang、Emer、Sze 提出层次化 mesh（HM-NoC）：簇内 all-to-all、簇间 mesh，可在高带宽单播、高复用广播以及两种组播模式间静态切换；iact / weight / psum 走独立网络。65nm 上稀疏 MobileNet、batch=1 时为 1470.6 inf/s、2560.3 inf/J，相对原版 Eyeriss 跑 MobileNet 快 12.6 倍、能效高 2.5 倍。HM-NoC 合计只占逻辑面积约 2.6%。
  https://arxiv.org/abs/1807.07928

- **2019-09** · 论文 · 背景 · CD-Xbar: A Converge-Diverge Crossbar Network for High-Performance GPUs（IEEE Transactions on Computers）
  指出 mesh 适合 manycore CPU，但 GPU 是 many-to-few-to-many 流量（大量 SM 汇聚到少量 LLC/内存控制器再散开），纯交叉开关又难以在高 SM 数下高频工作。CD-Xbar 用本地交叉开关把 SM 收敛后再用全局交叉开关散到 LLC/MC。文中相对同等对剖带宽的 mesh，面积/功耗分别降 52.5%/48.5%，性能平均高 13.9%，距理想全连接交叉开关 2.9%。
  https://www.computer.org/csdl/journal/tc/2019/09/08673612/1ciKE7LYgr6

- **2019-10** · 论文 · 背景 · Simba: Scaling Deep-Learning Inference with Multi-Chip-Module-Based Architecture（MICRO 2019）
  NVIDIA 等实现并流片 36 个 chiplet 的推理 MCM：层次化互联明确分成同一 chiplet 上的 NoC 与封装上的 NoP。单 chiplet 峰值 4 TOPS，整包最高 128 TOPS、6.1 TOPS/W；ResNet-50 batch=1 为 1988 images/s、延迟 0.50 ms。用三种 tiling 优化缓解 chiplet 间通信，相对基线映射最高加速 16%。是把「片上」和「封装内」分开讨论的经典对照。
  https://research.nvidia.com/publication/2019-10_simba-scaling-deep-learning-inference-multi-chip-module-based-architecture

- **2019-12-07** · 论文 · 背景 · Dissecting the Graphcore IPU Architecture via Microbenchmarking（arXiv:1912.03413）
  Citadel 对初代 IPU（1216 tile、每 tile 256 KiB 本地内存）做互连实测：片上 exchange 在全 tile 随机目的地的 all-to-all 负载下聚合带宽 7.7 TB/s，每 tile 约 6.3 GB/s 且几乎不随并发数下降。同列 tile 点到点延迟约 37–59 ns（59–95 拍）。IPU-Link 是片外（同板单向 55 GB/s，跨板约 28 GB/s），不要算进片上 NoC。编程模型是 BSP，exchange 为通信相位提供硬件 all-to-all。
  https://arxiv.org/abs/1912.03413

- **2020-05** · 论文 · 背景 · Think Fast: A Tensor Streaming Processor (TSP) for Accelerating Deep Learning Workloads（ISCA 2020）
  Groq 把芯片按功能切成存储与向量/矩阵运算条带，用确定性张量流而不是传统包交换 NoC 做片上搬运；指令由编译器静态调度，避免运行时仲裁带来的抖动。这是「编译器当互连控制面」的极端例子，后续 LPU 宣传多由此架构延伸，但公开微观细节仍以这篇为准。
  https://www.computer.org/csdl/proceedings-article/isca/2020/09138986/1lsasZYR61O

- **2022-03-22** · 业界 · GPU · NVIDIA Hopper Architecture In-Depth（NVIDIA 技术博客）
  官方确认 H100 用分区交叉开关结构让 L2 就近缓存与 GPC 直接相连的访存；并引入 thread block cluster 与 distributed shared memory，允许同一 GPC 内多个 SM 的共享内存之间直接 load/store/atomic，而不必绕 L2。L2 容量写为 50 MB，HBM3 带宽超过 3 TB/s。NVLink / NVLink Switch 是片外 scale-up，文中需与片上路径分开读。
  https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/

- **2022-08** · 演讲 · 加速器 · Tesla Dojo Microarchitecture（Hot Chips 34；IEEE Micro 2023 扩展版）
  D1 在 TSMC 7nm、645 mm² 上集成 354 个节点、440 MB SRAM，峰值 362 TFLOPS（FP16/BF16/CFP8 口径，官方摘要），时钟约 2 GHz。片上是 2D mesh；Chips and Cheese 根据演讲整理为每个方向 2×64B 链路。节点本地 SRAM 1.25 MB。5×5 个 D1 组成 Training Tile，ServeTheHome 现场记录边带宽 4.5 TB/s，这已是晶圆级/模块级互连，不是单芯片 NoC。IEEE Micro 正式文本：The Microarchitecture of DOJO, Tesla’s Exa-Scale Computer。
  https://www.computer.org/csdl/magazine/mi/2023/03/10078146/1LH8HyZD3ws

- **2023-05** · 论文 · 加速器 · Cerebras Architecture Deep Dive: First Look Inside the Hardware/Software Co-Design for Deep Learning（IEEE Micro / 源自 Hot Chips 34）
  Sean Lie 介绍晶圆级引擎：细粒度数据流核、分布式 SRAM，以及专为 ML 训练设计的片上与片外互连。官方博客给出 WSE-2 为 2.6 万亿晶体管、85 万核。集群级的 SwarmX / MemoryX 是把片上 fabric 的广播–规约语义延伸到系统，本身不是片上 NoC。
  https://www.computer.org/csdl/magazine/mi/2023/03/10123162/1N3MpzfExos

- **2023-04** · 论文 · 组播 · URMP: using reconfigurable multicast path for NoC-based deep neural network accelerators（The Journal of Supercomputing）
  针对 NoC 型 DNN 加速器中权重/激活的一对多分发，提出可重构组播路径，减少重复单播占用的链路与延迟。属于「把 DNN 规整流映射成可配置组播」这条工程线。
  https://link.springer.com/article/10.1007/s11227-023-05255-7

- **2024-04-10** · 业界 · 加速器 · Our next generation Meta Training and Inference Accelerator（Meta 官方博客）
  下一代 MTIA 仍是 8×8 PE 阵列，官方写明「改进的 NoC 把带宽翻倍，并允许 PE 之间低延迟协同」。片上 SRAM 从 128 MB / 800 GB/s 提到 256 MB / 2.7 TB/s，PE 本地存储 384 KB、1 TB/s/PE，主频 1.35 GHz（上一代 800 MHz）。这是少数由厂商直接承认「改 NoC」的公开材料；路由器微结构未披露。
  https://ai.meta.com/blog/next-generation-meta-training-inference-accelerator-AI-MTIA/

- **2024-05-13** · 论文 · 加速器 · SambaNova SN40L: Scaling the AI Memory Wall with Dataflow and Composition of Experts（arXiv:2405.07518；Hot Chips 36 同期演讲）
  可重构数据流加速器，片上分布式 SRAM + 封装内 HBM + 封装外 DDR 三层存储；RDU 之间另有专用互连做 scale-up。文中 8 路 RDU 相对未融合基线在若干基准上加速 2–13 倍。片上是数据流图上的近邻/流式搬运，RDU 间网络不要写成 NoC。
  https://arxiv.org/abs/2405.07518

- **2024-09-26** · 论文 · 设计思路 · FlooNoC: A 645 Gbps/link 0.15 pJ/B/hop Open-Source NoC…（arXiv:2409.17606；IEEE TVLSI 2025）
  ETH Zurich 面向 AI 加速器的**大块数据搬运**（相对 cache-line 相干流量）开源 NoC：宽 AXI4 链路、多流 DMA 做端到端排序、短消息另走专用物理链路。12nm 上 8×4 mesh、288 个 RISC-V 核，单链路 645 Gbps，整网聚合 103 Tbps，每跳 0.15 pJ/B（0.8 V），计算 tile 面积开销 3.5%。相对传统多层 AXI 互连面积少 30%，同 floorplan 算力高 47%。后续 Collective-Capable NoC 即在此上扩展。
  https://arxiv.org/abs/2409.17606

- **2025-02-04** · 教程 · 设计思路 · How to Think About TPUs（Google DeepMind *How to Scale Your Model*）
  把 TensorCore（MXU 脉动阵列、VPU、VMEM）和 HBM 讲清楚，并明确 ICI、光交换、3D torus 是**芯片之间**的互连。TPU7x 去掉 megacore，改为两个核之间的高带宽片内链路。读 TPU 时不要把 ICI 当成片上 NoC；脉动阵列本身是运算数据通路，也不是包交换网络。
  https://jax-ml.github.io/scaling-book/tpus/

- **2025-01** · 论文 · GPU · Dissecting the NVIDIA Hopper Architecture through Microbenchmarking and Multiple Level Analysis（arXiv:2501.12084）
  用微基准测量 Hopper，专章讨论 distributed shared memory（DSM）等 SM 间通信，以及 Tensor Core / TMA 等。提供了官方博客之外、可复现的片上通信行为数据，适合和「L2 交叉开关 + GPC 内 SM-to-SM」这一分层对照着读。
  https://arxiv.org/abs/2501.12084

- **2025-02-26** · 论文 · 组播 · A Multicast-Capable AXI Crossbar for Many-core Machine Learning Accelerators（arXiv:2502.19215）
  Colagrande 与 Benini：在 AXI 交叉开关上做轻量组播，最大可物理实现的 16×16 交叉开关面积/时序开销约 12% 和 6%；接到开源 288 核加速器后，GEMM 加速 29%。文中也把 Hopper 的 SM-to-SM 网络作为工业界需要组播/近邻交换的旁证。这是后续 mesh 上集合通信 NoC 的前置工作。
  https://arxiv.org/abs/2502.19215

- **2025-04** · 论文 · 仿真 · NoCDAS: A Cycle-Accurate NoC-Based Deep Neural Network Accelerator Simulator（ACM TOMACS 35(4)）
  周期精确的 NoC-DNN 加速器模拟器，针对已有工具在微结构与执行时间上不够准的问题。综述部分回顾了 mesh 上的映射、组播以及把 Eyeriss 一类阵列扩成层次 2D mesh 的做法。适合做设计空间探索，而不是某一款商用芯片的规格来源。
  https://doi.org/10.1145/3729169

- **2025-04** · 论文 · 拓扑 · HT-NoC: Reconfigurable High Throughput Network-on-Chip for AI Dataflow Accelerators（ARC 2025）
  针对全连接层权重分发带宽瓶颈，用可重构路由器连接在 mesh 基线上把延迟降到 1/4、能量降到约 1/2.7；接入 dataflow 加速器后，Transformer 的 FFN 相对所比较的脉动阵列加速器快 3 倍。说明「为权重广播改拓扑」仍是 2025 年的活题目。
  https://doi.org/10.1007/978-3-031-87995-1_2

- **2024** · 文档 · 加速器 · AWS Trainium2 Architecture（AWS Neuron 官方文档）
  每颗 Trainium2 有 8 个 NeuronCore-v3、96 GiB HBM、2.9 TB/s、DMA 3.5 TB/s。官方把 NeuronLink-v3（每芯片 1.28 TB/s）和 16 个 CC-Core 明确写成**芯片之间**的集合通信与扩容。公开文档几乎不展开 8 个 NeuronCore 之间的片上互连微结构；引用时不要把 NeuronLink 写成 NoC。
  https://awsdocs-neuron.readthedocs-hosted.com/en/latest/about-neuron/arch/neuron-hardware/trainium2.html

- **2025-08-30** · 论文 · 功耗 · Bit Transition Reduction by Data Transmission Ordering in NoC-based DNN Accelerator（arXiv:2509.00500）
  在 NoC 型 DNN 加速器上通过传输排序减少位翻转，从而降动态功耗。说明除了拓扑与组播，链路翻转率也已成为 AI NoC 的优化目标。
  https://arxiv.org/abs/2509.00500

- **2026-03-24** · 论文 · 经验分享 · Numerical Kernels on a Spatial Accelerator: A Study of Tenstorrent Wormhole（arXiv:2603.23343，HPEC 2026）
  把稀疏数值核与共轭梯度映射到 Wormhole 的空间计算与 2D torus NoC 上，并与 NVIDIA GPU 对比。重点是：片上显式核间通信取代「经共享缓存/片外存储转弯」，以及把科学计算核塞进为神经网络设计的空间互连时会遇到的映射问题。
  https://arxiv.org/abs/2603.23343

- **2026-03-27** · 论文 · 集合通信 · A Lightweight High-Throughput Collective-Capable NoC for Large-Scale ML Accelerators（arXiv:2603.26438v2，MLSys 2026）
  在 FlooNoC 上加入硬件组播、规约和屏障，并用 Direct Compute Access 让路由器借用 cluster 的 FPU 做网内规约。TSMC 7nm、1 GHz 下全功能路由器面积开销 16.9%，tile 级 <1%。1–32 KiB 上组播/规约几何平均加速 5.3× / 2.8×；SUMMA GEMM 在大 mesh 上最高估得 3.8×，FusedConcatLinear 最高 2.4×，能量最高约 1.17×。开源实现基于 pulp-platform/FlooNoC。本目录另有深度笔记。
  https://arxiv.org/abs/2603.26438

- **2026-09** · 论文 · GPU · Dissecting How Die Scaling Breaks GPU Fine-grained Scheduling（arXiv:2609.24270）
  用微基准揭示 H200/B200 上 L2 被分成与内存亲和的分区，中间由 LTC fabric 相连；远端 HBM 带宽受这块 fabric 限制，而不是 HBM 本身。跨分区加载会把数据复制进本地 L2（H200 再访问约 310 拍、B200 约 360 拍，接近本地 L2 命中）。说明现代 GPU「片上互连」已是多分区、甚至多 die 的 NUMA 结构，和教科书交叉开关不是一回事。
  https://arxiv.org/abs/2609.24270

- **2026-11** · 文档 · 加速器 · Cerebras WSE-3 / WSE-3 Turbo 产品页与 SDK：Wafer-Scale Engine Architecture（官方）
  产品页（本轮抓取，页面同时介绍 WSE-3 Turbo）写明 WSE-3 有 44 GB 片上 SRAM、43.2 PB/s 存储带宽，wafer-scale fabric 内部带宽 53.5 PB/s；WSE-3 Turbo 为 46,225 mm²、4 万亿晶体管、90 万核、250 petaflops。SDK 把机制写死：2D mesh，邻居之间单周期发送 32-bit wavelet，路由走 24 条 color 虚通道，CE 只能经本 PE 的 router（RAMP）与四邻居通信，不能直接读写别人的内存。缺陷通过冗余核与冗余路由绕开。
  https://cerebras.ai/product-chip
  https://sdk.cerebras.ai/computing-with-cerebras

- **2026-11** · 文档 · 加速器 · Tenstorrent Blackhole / Wormhole NoC ISA 文档（官方开源）
  目前公开资料里对商用 AI 芯片 NoC 写得最细的一套：双 2D torus、方向相反；Blackhole 上 flit 为 512 bit、时钟 1.35 GHz（Wormhole 为 256 bit @ 1 GHz），路由器到邻居 每拍 1 flit、延迟 9 拍，NIU–router 约 5 拍。支持矩形广播、posted 写、L1 原子；虚通道由 dateline / class / buddy 三位组成。硬件保证常见事务无死锁，但 VC_LINKED、不预约路径的广播、非 0 仲裁优先级要把部分责任交给软件。本目录另有深度笔记。
  https://github.com/tenstorrent/tt-isa-documentation
  https://raw.githubusercontent.com/tenstorrent/tt-isa-documentation/main/BlackholeA0/NoC/README.md

- **2026-11-17** · 论文 · chiplet · LASH-PAT: Deadlock-Free Adaptive Shortest-Path Routing for Inter-Chiplet Interconnects（arXiv:2611.22937）
  ETH Zurich 的 Iff 与 Hoefler 针对不规则封装内 chiplet 互联（ICI）做路由：维序路由依赖规则 mesh，新拓扑用不上。他们把数据中心里九种无死锁路由拿到 ICI 上评，发现转弯模型有路径多样性、分层路由保最短路。提出的 LASH-PAT 在分层最短路之上增加多条最短下一跳，并按局部拥塞自适应选择，同时用更细的路径到虚层分配来控制虚层数。相对每种拓扑/流量/指标上最好的基线，吞吐提高 21.15%、每包能量降 12.77%，延迟与最低延迟基线相当；相对吞吐最高的转弯基线 SCB，吞吐高 31.92%、每包能量低 16.61%。用 BookSim2 在 Mesh、Torus、Folded Torus、HexaMesh、FoldedHexaTorus（64 或 61 个路由器）上评估。这是封装内 ICI 路由，文中把每颗 chiplet 内部 NoC 抽象成单个路由器；不要与 TPU 的片间 ICI 或 NVLink/UALink 混为一谈。最坏路由表约 20 Kbit，文中估 7 nm 约 0.001 mm²。本目录另有深度笔记。
  https://arxiv.org/abs/2611.22937

- **2026-11** · 论文 · 加速器 · Pistil: A Decoupled Pipeline Architecture for Sustained Memory Bandwidth across a 20-Chiplet 2.5D SiP for Edge SLM Inference（MICRO 2026）
  Harvard 流片并测试的边缘 SLM 推理 SiP：四个 Flower，各含 1 颗 Pistil 计算芯片和 4 颗 RPC-DRAM，共 20 个 chiplet、封装容量 512 MB。对比表写明本工作逻辑工艺 16 nm、4 颗逻辑芯片、SiP 逻辑面积 25 mm²、0.8 V、25–800 MHz。片上把存储、计算和网络流水线解耦；封装内相邻 Pistil 走 A/B 链路，出封装走 X 链路（scale-up，不要和封装内链路混为一谈）。A/B/X 是自定义并行接口 XLX，最高 600 MB/s，链路层为打包的 AXI。文中 800 MHz 的 Energy Summary 给出 Die-to-Die Link 15.8 pJ/b。设计意图是计算芯片紧挨本地 DRAM，Pistil 间只传较小张量。代表稠密 SLM 上 decode 维持峰值存储带宽的 98% 以上，在 5 W 边缘系统功耗和面积预算内达到 80–250 tokens/s，相对 Jetson Nano 延迟和每 token 能量最高分别低 7.6 倍和 7.8 倍。多封装扩展仿真中，高封装数下瓶颈从存储带宽转到 chiplet 间集合通信。注意：流片原型的 RPC-DRAM 接口因物理设计问题未能跑到目标 800 MHz。
  https://sites.harvard.edu/vlsiarch/files/2026/10/adiletta-micro2026-pistil-decoupled-pipeline.pdf

- **2026-11-17** · 论文 · 路由 · PAISF: A Partially Adaptive In-Order Selection Function for Routing in On-Chip, Inter-Chiplet, and Wafer-Scale Networks（arXiv:2611.22772）
  与 LASH-PAT 同日提交、同一组作者（Iff、Oertig、Weber、Benini、Hoefler；ETH Zurich）。路由算法拆成保证无死锁的路由函数（RF）和负责选路、有时还要保序的选择函数（SF）。本文提出 ISF 与 PAISF：用包头里的熵值做哈希来选定下一跳（通道, VC）；同一消息若需保序就赋相同熵，从而走同一路径、同一 VC。PAISF 只在注入路由器按下游输入缓冲占用选第一跳，并记住每个端点最近一次的熵与下一跳，以免同一消息被拆到不同路径。相对确定性 RF（评估里用 LASH-TOR）、确定性 SF（DET）以及 Multi 这三种保序方案，平均饱和吞吐提高 15.2%，每包能量和负载下延迟分别降 12.1% 与 11.3%，零负载延迟升高 3.3%。评估覆盖片上 NoC、无源基板与有源中介层 ICI，以及带专用互连晶圆的间接 WSI；仿真器为 BookSim2。GPU trace 来自 Llama-7B 训练。这是片上 / 封装内 / 晶圆级网络的路由选择，不是机柜级 scale-up。本目录另有深度笔记。
  https://arxiv.org/abs/2611.22772

- **2022-09-01** · 经验分享 · 加速器 · Hot Chips 34 – Tesla’s Dojo Microarchitecture（Chips and Cheese）
  基于 HC34 演讲的独立整理：mesh「每个方向 2×64B 链路」、节点 5 个 64B SRAM 端口、D1 无片上 HBM/PCIe，经 DIP 出系统，die 边延迟约 100 ns。适合与 IEEE Micro 正文对照；数字以演讲原片和正式论文为准，这篇是可读的工程转述。
  https://old.chipsandcheese.com/2022/09/01/hot-chips-34-teslas-dojo-microarchitecture/

- **2022-08-23** · 经验分享 · 加速器 · Tesla Dojo AI Tile Microarchitecture（ServeTheHome 现场）
  HC34 当场记录：354 节点/片、1.25 MB SRAM/节点、2D mesh、Tile 边 4.5 TB/s、不保证端到端排序、目的地靠计数同步、编译器要建同步树、软件绕死节点。把「片上网」和「Tile / Z-plane」分层讲清楚了。
  https://www.servethehome.com/tesla-dojo-ai-system-microarchitecture/

- **2022-08-23** · 经验分享 · 加速器 · Cerebras Wafer Scale Engine WSE-2 and CS-2 at Hot Chips 34（ServeTheHome）
  现场记录 WSE-2 / CS-2 演讲，可与 IEEE Micro 2023 深潜文对照。注意把晶圆上 PE mesh 与后来的 SwarmX 集群织物分开。
  https://www.servethehome.com/cerebras-wafer-scale-engine-wse-2-and-cs-2-at-hot-chips-34/

- **2025-11-18** · 经验分享 · 加速器 · Moreh：Tenstorrent AI Data Center Solution System Architecture（合作方公开 PDF）
  把 Wormhole 写成 10×12 网格（80 Tensix + GDDR/Ethernet/PCIe 等），统一 2D torus NoC；Wormhole 每方向 32 B/cycle，Blackhole 64 B/cycle；两套方向相反的 router。片间 Ethernet 与 Galaxy 机柜 mesh 是另一层。数字需与官方 ISA（时钟、flit 宽度）交叉验证，本文提供了「谁连到 NoC 上」的系统图。
  https://moreh.io/assets/moreh-tenstorrent-ai-data-center-solution-system-architecture-251118.pdf

- **2026-09** · 论文 · 加速器 / 组播 · MeshKV: A Network-on-Chip KV Cache Fabric for Scalable Transformer Decoding Accelerators（arXiv:2609.19207）
  UCLA Dong Liu、Columbia Yanxuan Yu 把 KV cache 视为通信基底，以包化流在轻量 NoC 上搬运 KV 块；TaKV 仿射条带化分散 home 降低热点，Mare 组播带验证的去重，Pad 在 credit 对齐 FIFO 后重叠预取、tile 乘与流式 softmax。8×8 FPGA 实现，LLaMA-2-7B/Mistral-7B，8K–32K 上下文：互连流量最多降 58%，KV 带宽利用率提升 2.1×，多流吞吐最多 1.9×。
  https://arxiv.org/abs/2609.19207

- **2026-11** · 论文 · 经验分享 / 实时 · Real-Time AI Acceleration on a 2D Spatial Dataflow Architecture（arXiv:2611.31556，波士顿大学）
  Shriram Raja、Anton Njavro 与 Richard West 对 Tenstorrent Blackhole（2D 核阵列 + NoC，开源运行时）做 profiling，建立同构同步数据流图形式的 WCET 任务模型，并在多核负载中加入 NoC 相关延迟（悲观 NoC 争用分析）。12,567 个任务配置上，估计值均高于观测最坏情况；单核多数情况高估 <100%、最大 <200%，多核 <500%。
  https://arxiv.org/abs/2611.31556

- **2026-11** · 论文 · chiplet · NoP Generator: Package-Aware Co-Design of Chiplet Systems（arXiv:2611.37169）
  复旦 Yishan Zhang 与 Lei Shen 的 Network-on-Package 协同设计框架：输入功能块、块间通信需求与可用工艺/封装技术，联合决定 chiplet 划分、工艺分配、片间拓扑与路由、floorplan，探索 2.5D 互连与 3D 堆叠组合，目标是最小化封装成本或在成本上限下最小化片间已装带宽（installed capacity）。7 个基准模拟商用处理器/加速器的 chiplet 设计；百万量产下成本导向搜索使几何平均封装成本较人工参考降 26.9%；以参考成本为上限时，容量导向搜索使已装容量与封装成本几何平均分别降 16.8% 和 2.1%。代码与基准开源。
  https://arxiv.org/abs/2611.37169
   140|
- **2026-11** · 论文 · 组播 · SparseWafer: Fast Dynamic Sparse Prefill on a Wafer-Scale Accelerator（arXiv:2611.39931，UConn）
  Jianchang Su、Yifan Zhang 与 Wei Zhang 在静态路由、带流控组播的晶圆级引擎上发现动态块稀疏注意力收益远小于跳过的计算量，原因是组播背压——路由只有在所有目的地都有空闲缓冲时才前进，接收同一 KV 流的 PE 因工作进度不同相互阻塞。SparseWafer 通过 query 行放置（共享同一选择决策的行循环分布到同一流的 PE 上）并证明此时任意缓冲深度下这些 PE 与单 PE 一样快；再加每个 head 的起始偏移，平衡共享同一 KV 流的多条组播路由，偏移只依赖张量形状、运行前固定。在 Cerebras SDK 的 WSE-3 模拟器及校准模型上，使用 XAttention 掩码，比常规放置的稀疏 prefill 快 1.31–1.49×（各模型最长上下文），稀疏相对稠密 prefill 加速从 1.13–1.35× 提升到 1.47–1.90×；RULER 上精度至多降 1.8 点。本目录另有深度笔记。
  https://arxiv.org/abs/2611.39931

- **2026-12-02** · 经验分享 · chiplet · Chiplet 已有 D2D，为什么还需要跨 Die NoC？（电子工程专辑转载路科验证）
  基于 Arteris 11 月 24 日技术文、FlexGen/Ncore Multi-Die 数据手册与 Chiplet Summit 2026 资料，总结：(a) FlexGen Multi-Die 在 NoC 与 PHY 间用专用 D2D Controller 把 NoC 内部协议直接封装为可配置 FLIT，不在 Die 边界恢复 AXI，可保留 VC、拥塞反馈、QoS 属性；(b) D2D Controller 支持最多 8 个独立收发虚拟通道 + Credit 流控，并延伸 Urgency/Pressure/Hurry QoS；文中给出 W ≥ B × Tcredit 的 credit 窗口估算（例：32GB/s、100ns 往返需约 3.2KB 在途窗口）；(c) Ncore Multi-Die 通过 GIU 连接各 Die 一致性 NoC（AMBA CXS.B 等接口），采用分层 NUMA 地址映射：每颗 chiplet 维护自己的地址表，每跨一次边界重新解码；(d) Ncore 支持最多 4 颗 Die、每 Die 最多 4 条链路，直接路由/经中间 Die 转发/可选多链路交织，提出 Sub-Assembly（预定义合法 Die 组合）与 Port Renaming（应对 chiplet 旋转的 GIU 逻辑端口重映射）。
  https://www.eet-china.com/mp/a543503.html

- **2026-09-01** · 论文 · 加速器 / 网内计算 · LLM Inference on IMC-NoC Architecture with Balanced Dataflow and Fine-Grained Parallelism（arXiv:2609.00857，NUS，Yimin Wang、Yue Jiet Chong、Xuanyao Fong）
  提出 LEAP：2D mesh NoC，每个 PE+router 称为 macro；router 同时含 NMC（scratchpad+矩阵乘逻辑）与 INC（in-router 互联与归约逻辑）。IMC PE 存静态权重、NMC 处理动态数据、INC 做部分和归约；软件侧做分区/映射/调度，并用 prefill-decode 解耦动态重配 PE 组织。摘要称相对商用 GPU 平台吞吐 ≥1.52×、能效 24.91×（正文对照 H100 的 LEAP-D）。对比表与 FRED、CINOC 等 in-router computing 并列，可作为「网内计算」脉络（与已收录的 Collective-Capable NoC 对照）的新增例子。macro 级分解中 router 占功耗 56.32%、面积仅 17.51%，因承担数据搬运与网内处理。
  https://arxiv.org/abs/2609.00857

- **2026-03-24** · 论文 · 晶圆级 / 3D 混合键合互联 · Network Design for Wafer-Scale Systems with Wafer-on-Wafer Hybrid Bonding（arXiv:2603.05266，ETH Zurich，Patrick Iff、Tommaso Bonato、Maciej Besta、Luca Benini、Torsten Hoefler）
  针对 WoW 面对面混合键合（如 TSMC SoIC-WoW）晶圆级 GPU 系统（26×33 mm reticle，含 8-GPC GPU 与本地 SRAM，考察 200/300 mm 晶圆、矩形与最大化利用率），指出同层相邻 reticle 无法直连，拓扑完全由上下晶圆 reticle 交叠布局决定。探索 Logic-on-Interconnect（LoI）与 Logic-on-Logic（LoL），采用虫孔交换 + credit 流控 + Dijkstra 最短路径 + SCB 无死锁路由。相对近似 2D mesh 的 radix-4 交错基线，在 LoI 下提出 Aligned（旋转 90° 对齐、互联连最多 6 个计算 reticle，交叠面积 45.5 mm²，10 µm pitch 下 2 TB/s 双向链路仅需 3.2 mm²）、Interleaved 与 Rotated（互联 reticle 22.98×32.53 mm 旋转 45°，实现计算与互联双向 radix-7，支持最高 6 TB/s 链路）；在 LoL 下提出 Contoured（H 形与十字形 reticle，2 TB/s 链路保留 98.5% reticle 面积，达 radix-5）。合成流量下吞吐最高提升 250%、延迟最高降 36%、每字节传输能耗最高降 38%（300 mm 饱和网络功耗约 4 kW，对比 15 kW 晶圆预算约占 1/4）；Llama-7B 训练 trace 平均网络延迟降至基线 60%（最佳 37%）。开源于 https://github.com/spcl/nw-design-for-wsi 。
  https://arxiv.org/abs/2603.05266

- **2026-12-15** · 论文 · 晶圆级 / MoE 解码互联 · Where the Interconnect Time Goes in MoE Decode — from System-on-Wafer to Scale-Out Clusters（arXiv:2612.24012，Huawei，Renzo Andri、Ahmet Caner Yüzügüler、Donato Francesco Falcone、Lukas Cavigelli）
  Memory-on-Logic 面对面键合 SoW：64 节点 8×8（reticle 尺寸 NPU，参考 Dojo InFO_SoW），等对剖代价下 2 TB/s folded torus / 4 TB/s mesh、15 ns/hop。用 boundness 把每 token 时间拆成本地 / 传输 / 延迟 / 同步三杠杆：共享专家每 8 节点复制 1 份使利用率 29%→64%；batch 1→2048 吞吐 2.0→167 ktoken/s（小 batch 访存主导，链路加宽收益极弱）；路由器级组播使 64 节点注入 MoE 字节降 1.7×，batch 4096 时与点对点 all-to-all 吞吐接近而 all-gather 落后 21%；folded torus 与 mesh 前沿几乎重合；batch-1 投机（τ₁=1.8）在 15–300 ns/hop 提速 1.49×–1.60×。附中文分析笔记 `noc/MoE_Decode_Interconnect_Boundness_论文分析.html`。
  https://arxiv.org/abs/2612.24012
