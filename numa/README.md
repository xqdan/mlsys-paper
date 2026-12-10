# numa

这个目录收集 dataflow 芯片和 3D DRAM 芯片上的 NUMA 编程模型笔记，关心三件事：数据放在哪个核或哪个 bank，计算跑在哪里，远端数据由谁、用什么方式搬过来。

## 怎么读

1. 先打开 [Dataflow与3D-DRAM芯片上的NUMA编程模型综述.html](Dataflow与3D-DRAM芯片上的NUMA编程模型综述.html)。这是正文，浏览器直接打开即可。页面样式与仓库里 `noc/AI芯片与GPU片上网络设计综述.html` 一致。
2. 需要追加或检索原始链接时，看 [entries.md](entries.md)。每条带日期（能查到就写）、类型、主题、一两句摘要和 URL。

本目录不收录论文 PDF，只链到正式公开页（arXiv、DOI、官方文档、作者博客）。

## 范围与边界

- 主体一：dataflow / 空间架构。包括 Cerebras WSE（PE 本地 SRAM、颜色路由、CSL、weight streaming、跨晶圆流水）、Graphcore IPU（tile 私有地址空间、BSP、exchange、Streaming Memory）、Tenstorrent（Tensix L1、NoC 上的 DRAM tile、TT-Metalium 的坐标寻址与异步 NoC 读写、interleaved / sharded buffer）、Groq TSP / LPU（编译期排程的流、逻辑共享物理分布的全局内存）、SambaNova SN40L（PMU / HBM / DDR 三层内存与 CoE 运行时）、Tesla Dojo（每核 SRAM、无虚拟内存）。每种架构都看分布式 SRAM 和近端 DRAM 的地址空间、放置与搬运抽象、编译器做了什么，以及本地与远端的代价。
- 主体二：3D DRAM 芯片，即 DRAM 与逻辑 die 直接堆叠或混合键合的 AI 加速器。包括 ATLAS、Helios、H2-LLM、Stratum、SiloBreaker、HiBand、Voxel、d-Matrix Raptor、阿里达摩院与紫光国芯 SeDRAM，以及 Tesseract、Neurocube、TOM、TETRIS、NDPBridge、Duplex 等近 vault / 近 bank 的局部性前作。重点是每个计算单元的本地与远端带宽和延迟、亲和与分区、调度，以及运行时和编译器支持。
- 主体三：软硬件协同和实际系统经验，包括个人博客和中文社区文章。
- 不写：多 die / chiplet GPU（如 MI300、B200）、CPU–GPU 统一内存、Grace Hopper、CXL、NVSHMEM 等，也不拿它们作对照。这一范围之前写过的一版已从本目录撤出，不提交。
- 相邻专题只从 NUMA 编程模型角度一句带过：集合通信见 `collective communication/`，片上网络见 `noc/`，纯 PIM / CIM 见 `arch/pim/`。

所有数字都回到已打开的来源；查不到的不写，或在正文里标注「未核实」。3D DRAM 方向的倍数多数来自仿真或作者自建基线，正文会标明证据类型。
