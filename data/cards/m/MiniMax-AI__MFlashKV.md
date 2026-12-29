# MiniMax-AI/MFlashKV

⭐ 3,517 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MiniMax-AI/MFlashKV) · 组织维护 · 中文 README

**GPU/NPU 直读直写 NVMe SSD 4KiB 块的加速器 I/O 库**

C++17 库，让加速器内核直接对 NVMe SSD 读写 4 KiB 块：每个 IoLink 拥有一个 NVMe I/O 队列对，应用按 link 分组请求，在原生 stream 上提交与完成两阶段批量操作。提供 CUDA、AMD HIP、摩尔线程 MUSA、昇腾 AIV 四种发起端后端，接受相同描述符布局；SSD 主机侧通过 mflashkv_target.ko 内核模块以独占或共享（实验）模式接管控制器；附带独立的 PureLRU GPU LRU 缓存管理器，与推理框架解耦构建。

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

- 四后端统一描述符接口：CUDA（GPUNetIO/RoCEv2 或本地 NVMe）、HIP（ROCm XIO）、MUSA（mlx5 直驱）、Ascend AIV（UDMA）
- GPU 发起的本地 NVMe I/O，无需 RDMA 网卡（Ampere 起用 cp.async/TMA）
- 独占模式保留盘上数据；共享模式保持 nvme 驱动绑定、仅借用 poll 队列
- PureLRU 独立 LRU 缓存管理器，支持 CUDA Graph 重放不同批量

## 适用场景

- LLM 推理中 KV cache 等大块数据的 SSD 直读直写
- 多 GPU/国产加速器环境下统一 RDMA/UDMA 存储访问
- 为 GPU 工作负载集成独立的 LRU 缓存管理
- 绕过文件系统对私有 NVMe 分区做原始块 I/O

## 场景标签

 · 领域:系统/存储 I/O 基础设施

## 证据(README 行号)

> L14: MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue p
> L61: PureLRU is a standalone, high-performance LRU cache manager for GPU workloads. It tracks integer keys and physical 
> L31: - **[2026/12/06]** Open-sourced MFlashKV with support for NVIDIA CUDA over RoCEv2 and Ascend AIV over UDMA.

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MFlashKV 星数(近 21 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 3847
    line [215, 1775, 2697, 2923, 3029, 3077, 3165, 3233, 3265, 3317, 3333, 3353, 3375, 3396, 3413, 3434, 3448, 3475, 3497, 3517, 3517]
```

2026-12-07 215 → 2026-12-29 3,517（+3,302）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `12a0374b9999` · [字段定义](../../DATASET.md)*
