# Photoroom/datago

⭐ 129 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Photoroom/datago) · 组织维护

**为 Python 图像 ML 训练提供 GB/s 级 Rust 并行 dataloader**

以 Rust 编写、作为 Python 模块使用的 dataloader，支持本地文件、WebDataset、Zarr（alpha）及 HTTP/VectorDB（dataroom）四类数据源。在 Python GIL 之外完成逐样本 IO、jpg/png 反序列化、图像对齐处理与可选序列化，经有界队列向 Python 交付 PIL 对象或共享 Rust 存储的只读 NumPy 视图，兼容 torch IterableDataset。支持宽高比分桶、裁剪缩放、分布式 rank/world-size、取消与超时控制。当前聚焦图像数据。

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

- Rust 多 worker 在 GIL 之外完成 IO 与解码，经有界队列交付样本
- 四种数据源：文件系统、WebDataset、Zarr（alpha）、dataroom HTTP
- 图像输出为 PIL 对象或共享 Rust 存储的只读 NumPy 视图，支持 torch IterableDataset
- 支持宽高比分桶、crop/resize、分布式加载与显式取消/超时

## 适用场景

- 为图像模型训练流水线提供高吞吐数据加载
- 读取本地大规模图像树或 WebDataset 分片并做分布式切片
- 以 NumPy/张量形式零拷贝消费解码后的图像数据

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: A Rust-written data loader which can be used as a python module. Handles several data sources, from local files to w
> L20: The selected source feeds a bounded queue. Multiple Rust workers load samples concurrently into a shared buffer. Py
> L27: Please note that in all the of the following cases, you can directly get an IterableDataset (torch compatible) with

## 星数曲线

```mermaid
xychart-beta
    title "Photoroom/datago 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-29", "2026-12-06"]
    y-axis "stars" 127 --> 130
    line [128, 129, 129]
```

2026-11-06 128 → 2026-12-06 129（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b8f366fe4efc` · [字段定义](../../DATASET.md)*
