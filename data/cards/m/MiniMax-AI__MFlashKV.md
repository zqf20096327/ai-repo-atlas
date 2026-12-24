# MiniMax-AI/MFlashKV

⭐ 3,434 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MiniMax-AI/MFlashKV) · 组织维护 · 中文 README

**GPU 发起 NVMe SSD 4KiB 块读写的多加速器 C++/CUDA 库**

MFlashKV 让加速器内核直接读写 NVMe SSD 上的 4 KiB 块：每个 IoLink 占用一个 NVMe I/O 队列对，请求按链路分组并在原生流上入队两个阶段。提供 NVIDIA CUDA（本地或经 DOCA GPUNetIO 走 RoCEv2）、AMD HIP（ROCm XIO）、摩尔线程 MUSA、昇腾 950 AIV（UDMA）四条数据路径，统一描述符接口。SSD 宿主机需运行接管控制器的内核模块 mflashkv_target.ko，接管前须卸载文件系统并停 I/O；写操作会覆盖块数据。另含独立的 GPU LRU 缓存管理器 PureLRU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四条发起端数据路径：CUDA、HIP、MUSA、昇腾 AIV，共用同一描述符接口
- GPU 发起本地 NVMe 访问（无 RDMA 网卡）或经 RoCEv2 远程访问
- 内核模块 mflashkv_target.ko 独占接管 NVMe 控制器
- 附带独立于推理框架的 GPU LRU 缓存管理器 PureLRU

## 适用场景

- 让 GPU 直接读取本地或远程 NVMe 上的数据块
- 为推理工作负载管理 GPU 上的键/槽位 LRU 缓存
- 在 CUDA/HIP/MUSA/昇腾多种加速器上复用同一块 I/O 接口

## 场景标签

 · 领域:系统基础设施/异构存储 I/O

## 证据(README 行号)

> L14: MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue p
> L23: The application owns payload memory and chooses the link for each request. Every backend accepts the same descripto
> L58: PureLRU is a standalone, high-performance LRU cache manager for GPU workloads. It tracks integer keys and physical 

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MFlashKV 星数(近 16 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 3755
    line [215, 1775, 2697, 2923, 3029, 3077, 3165, 3233, 3265, 3317, 3333, 3353, 3375, 3396, 3413, 3434]
```

2026-12-07 215 → 2026-12-24 3,434（+3,219）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `27ccdf8eb6aa` · [字段定义](../../DATASET.md)*
