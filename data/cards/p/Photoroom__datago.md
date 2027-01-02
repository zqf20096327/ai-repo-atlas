# Photoroom/datago

⭐ 129 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Photoroom/datago) · 组织维护

**给 Python 图像 ML 训练用的 Rust 并行 dataloader**

以 Rust 编写、通过 Python 模块调用的 dataloader，在 Python GIL 之外处理逐样本 IO、jpg/png 反序列化、可选图像对齐处理与序列化。支持本地文件、WebDataset、DB（HTTP）与 Zarr（alpha）四类数据源，经有界队列由多个 Rust worker 并发加载，图像可输出为 PIL 对象或共享 Rust 存储的只读 NumPy 视图。提供种子化洗牌、跨 pass 磁盘缓存、分布式 rank/world-size 设置与取消机制；当前聚焦图像数据，DB 源暂不支持种子洗牌，共享缓存不支持 NFS 等网络文件系统。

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

- Rust 多 worker 并发加载，逐样本 IO 与解码在 GIL 之外执行
- 图像输出为 PIL 对象或共享 Rust 存储的只读 NumPy 视图
- 支持文件/WebDataset/DB/Zarr 四类源与分布式 rank/world-size 设置
- 种子化洗牌、跨 pass 磁盘缓存与有界队列、取消机制

## 适用场景

- 为图像模型训练提供 torch 兼容的 IterableDataset 数据流
- 从 WebDataset tar 分片或 S3 上的 Zarr 数组读取训练样本
- 多机多卡训练中为各 rank 提供不重叠的数据切片与缓存共享

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: A Rust-written data loader which can be used as a python module. Handles several data sources, from local files to w
> L21: The selected source feeds a bounded queue. Multiple Rust workers load samples concurrently into a shared buffer. Py
> L28: Please note that in all the of the following cases, you can directly get an IterableDataset (torch compatible) with

## 星数曲线

```mermaid
xychart-beta
    title "Photoroom/datago 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 128 --> 130
    line [129, 129]
```

2026-12-03 129 → 2027-01-02 129（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `4bddd170676a` · [字段定义](../../DATASET.md)*
