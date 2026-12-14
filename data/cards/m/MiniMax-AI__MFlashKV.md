# MiniMax-AI/MFlashKV

⭐ 3,165 · C++ · MIT · 推送 2026-12-14 · [GitHub](https://github.com/MiniMax-AI/MFlashKV) · 组织维护

**GPU/NPU 直读直写 NVMe SSD 4KiB 块的加速 I/O 库**

MFlashKV 提供加速器内核直接读写 NVMe SSD 上 4 KiB 块的能力：每个 IoLink 独占一对 NVMe I/O 队列，应用按链路分组请求并在原生 stream 上入队两阶段操作。支持 NVIDIA CUDA（本地队列或经 DOCA GPUNetIO 的 RoCEv2）与 Ascend 950 AIV（UDMA 队列）两种后端，共享同一描述符数组布局。SSD 侧由内核模块 mflashkv_target.ko 独占接管控制器；写操作会覆写块内容，需使用专用离线 SSD。以源码 make 构建，附 read/write 示例。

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

- CUDA 与 Ascend 双后端共享同一描述符数组与状态布局
- 支持本地 NVMe 与 RoCEv2 远程（DOCA GPUNetIO verbs）两种数据路径
- 内核模块接管 NVMe 控制器，接管保留盘上数据
- 队列深度可选 256/512/1024/2048，默认构建 sm_90

## 适用场景

- 让 GPU/NPU 直接访问 NVMe 上的数据块而不经文件系统
- 跨机通过 RoCEv2 远程读写 SSD 上的块
- 在专用离线 SSD 上做块级读写实验

## 场景标签

 · 领域:系统基础设施/加速器存储 I/O

## 证据(README 行号)

> L1: # MFlashKV
> L6: CUDA: SM90+
> L12: MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue p

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MFlashKV 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 0 --> 3363
    line [215, 1775, 2697, 2923, 3029, 3077]
```

2026-12-07 215 → 2026-12-14 3,077（+2,862）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `c4d73256c6af` · [字段定义](../../DATASET.md)*
