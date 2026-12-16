# MiniMax-AI/MFlashKV

⭐ 3,233 · C++ · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MiniMax-AI/MFlashKV) · 组织维护

**让 GPU/NPU 加速器内核直接读写 NVMe SSD 4KiB 块的 I/O 库**

提供加速器内核与 NVMe SSD 之间的块级读写路径：每个 IoLink 占用一个 NVMe I/O 队列对，应用按 link 分组请求，在原生 stream 上提交与完成两阶段批处理。双后端共享同一描述符布局：CUDA 后端经本地队列或 DOCA GPUNetIO 的 RoCEv2 队列对访问；Ascend 后端经 UDMA 队列访问 CPU URMA 端点导出的段。SSD 侧由内核模块独占接管控制器并导出队列与数据槽。附带独立的 GPU LRU 缓存管理器 PureLRU，构建依赖各硬件 SDK，仅支持 Linux。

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

- CUDA 与 Ascend 双后端接受相同的描述符数组与状态布局
- GPU 可不经 RDMA 网卡直接管理本地 NVMe 队列并写门铃
- 内核模块独占接管 NVMe 控制器，导出队列、数据槽与 doorbell 接口
- PureLRU：独立于推理框架的 GPU LRU 缓存管理器，支持 CUDA Graph 重放

## 适用场景

- 推理场景下让 GPU 直接批量读写 SSD 上的 KV 缓存页
- GPU 主机上绕过文件系统对离线 SSD 做块级读写
- 跨主机经 RoCEv2 从 GPU 发起远端 NVMe 读写
- GPU 工作负载中管理整数键到物理槽位的 LRU 缓存

## 场景标签

 · 领域:系统基础设施/GPU 存储加速

## 证据(README 行号)

> L12: MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue p
> L50: PureLRU is a standalone, high-performance LRU cache manager for GPU workloads. It tracks integer keys and physical 
> L16: |NVIDIA CUDA|A GPU warp drives a local NVMe queue or a RoCEv2 RC queue pair through DOCA GPUNetIO.|Batch descriptor

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MFlashKV 星数(近 8 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 0 --> 3534
    line [215, 1775, 2697, 2923, 3029, 3077, 3165, 3233]
```

2026-12-07 215 → 2026-12-16 3,233（+3,018）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `2de26a480e92` · [字段定义](../../DATASET.md)*
