# MiniMax-AI/MFlashKV

⭐ 3,564 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/MiniMax-AI/MFlashKV) · 组织维护

**GPU 直连 NVMe SSD 的 4 KiB 块读写 I/O 库**

以 C++17/CUDA 库形式提供的 I/O 层，让 NVIDIA/AMD/摩尔线程/昇腾的加速器内核直接读写 NVMe SSD 上的 4 KiB 块，无需文件系统：通过 IoLink 持有 NVMe 队列对，按链接分组请求并经原生流提交/完成两阶段批处理。提供 CUDA、HIP、MUSA、昇腾 AIV 四种发起端后端与 Linux 内核态 target 模块（独占/共享两种模式），附带 PureLRU——独立于推理框架的 GPU LRU 缓存管理器。构建依赖各后端 SDK 与 RDMA 库，写入操作会覆盖所选块。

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

- 四种加速器后端（CUDA/HIP/MUSA/昇腾 AIV）共享同一 C++ API
- 内核模块 mflashkv_target.ko 提供独占与共享两种 NVMe 接管模式
- PureLRU：可独立构建、支持 CUDA Graph 回放的 GPU LRU 缓存管理器
- 支持本地 NVMe 直写与 RoCEv2 远程传输两种路径

## 适用场景

- 为 GPU 推理系统提供绕过文件系统的 SSD 直读直写
- 本地与远程（RoCEv2）SSD 作为加速器侧 KV 存储介质
- GPU 工作负载中管理整数键到物理槽位的 LRU 缓存

## 场景标签

 · 领域:系统基础设施/GPU 存储

## 证据(README 行号)

> L14: MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue p
> L65: PureLRU is a standalone, high-performance LRU cache manager for GPU workloads. It tracks integer keys and physical 

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MFlashKV 星数(近 23 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 3887
    line [215, 1775, 2697, 2923, 3029, 3077, 3165, 3233, 3265, 3317, 3333, 3353, 3375, 3396, 3413, 3434, 3448, 3475, 3497, 3517, 3545, 3554, 3554]
```

2026-12-07 215 → 2027-01-02 3,554（+3,339）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `cd6bdcbd8fee` · [字段定义](../../DATASET.md)*
