# MiniMax-AI/MFlashKV

⭐ 2,697 · C++ · MIT · 推送 2026-12-10 · [GitHub](https://github.com/MiniMax-AI/MFlashKV) · 组织维护 · 中文 README

**让 GPU/NPU 内核直接读写 NVMe SSD 4 KiB 块的库**

C++17/CUDA 编写的加速器存储访问库：在 SSD 宿主机上通过内核模块独占 NVMe 控制器并导出 I/O 队列、数据槽与 doorbell，发起端以 GPU warp 经 DOCA GPUNetIO 走 RoCEv2，或以 Ascend 950 AIV 经 UDMA 队列访问段；两个后端共用同一描述符布局，应用程序按 link 分组请求并在原生流上提交两阶段操作。面向需要绕过文件系统、直接块级访问 NVMe 的高性能存储/系统开发者；README 明确 write 示例会覆写块数据，要求使用可覆写的专用离线 SSD。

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

- 双后端（NVIDIA CUDA / Ascend 950 AIV）接受相同描述符数组与状态布局
- mflashkv_target.ko 内核模块独占 NVMe 控制器并导出队列与数据槽
- 提供 read/write 示例与 4 KiB 块级读写，队列深度可选 256–2048
- 接管控制器保留 SSD 数据，支持卸载模块后重新绑定原生驱动恢复

## 适用场景

- 让 GPU 内核直接读写远端/本地 NVMe SSD 上的 4 KiB 块
- 为 KV 缓存等数据构建绕过文件系统的块级存取路径
- 在 Ascend 950 AIV 环境验证 UDMA/URMA 传输链路

## 场景标签

 · 领域:系统软件/加速器存储 I/O

## 证据(README 行号)

> L12: MFlashKV lets accelerator kernels read and write 4 KiB blocks on an NVMe SSD. Each IoLink owns one NVMe I/O queue p
> L16: |NVIDIA CUDA|A GPU warp drives a RoCEv2 RC queue pair through DOCA GPUNetIO.|Batch descriptors, CUDA API|
> L17: |Ascend 950 AIV|An AIV drives a dedicated UDMA queue to segments exported by a local CPU URMA endpoint.|Batch descr

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MFlashKV 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 0 --> 2945
    line [215, 1775, 2697]
```

2026-12-07 215 → 2026-12-10 2,697（+2,482）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `67f2e9650b5e` · [字段定义](../../DATASET.md)*
