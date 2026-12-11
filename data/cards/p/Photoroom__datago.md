# Photoroom/datago

⭐ 129 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/Photoroom/datago) · 组织维护

**给 Python 图像 ML 工作负载提供 GB/s 数据加载的 Rust dataloader**

以 Python 模块形式使用的 Rust 数据加载器，覆盖本地文件、WebDataset、HTTP/DB（dataroom）与 Zarr（alpha，本地或 S3）四类数据源。在 Python GIL 之外完成逐样本 IO、jpg/png 解压缩、可选视觉处理（图像对齐、裁剪缩放、宽高比分桶）与可选序列化；图像以 PIL 对象或共享 Rust 存储上的只读 NumPy 视图返回，支持有界缓冲、取消、分布式 rank/world-size 加载及远程读取磁盘缓存。当前聚焦图像数据，暂不支持其他数据形态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四类数据源（文件/WebDataset/HTTP DB/Zarr）统一有界队列与多 Rust worker 并发加载
- PIL 或只读 NumPy 零拷贝视图输出，dtype 保留 uint8/uint16/float32
- rank/world-size 分布式加载、磁盘 LRU 缓存与取消/超时生命周期管理
- 提供 torch 兼容的 IterableDataset（DatagoIterDataset）

## 适用场景

- 为图像训练流水线提供高吞吐数据加载
- 从 WebDataset tar 分片或 S3 上的 Zarr 数组读取样本
- 多 rank 分布式训练时做均衡分片与本地缓存

## 场景标签

 · 领域:机器学习基础设施/数据加载

## 证据(README 行号)

> L6: A Rust-written data loader which can be used as a python module. Handles several data sources, from local files to w
> L20: The selected source feeds a bounded queue. Multiple Rust workers load samples concurrently into a shared buffer. Py
> L24: You can simply install datago with `[uv] pip install datago`

## 星数曲线

```mermaid
xychart-beta
    title "Photoroom/datago 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-29", "2026-12-11"]
    y-axis "stars" 127 --> 130
    line [128, 129, 129]
```

2026-11-12 128 → 2026-12-11 129（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ca5294d751f8` · [字段定义](../../DATASET.md)*
