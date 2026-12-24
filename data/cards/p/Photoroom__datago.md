# Photoroom/datago

⭐ 129 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Photoroom/datago) · 组织维护

**面向图像 ML 训练的 Rust 实现高性能 Python 数据加载器**

以 Rust 编写、以 Python 模块使用的 dataloader，在 Python GIL 之外处理逐样本 IO、jpg/png 反序列化、可选视觉处理与序列化。支持本地文件、WebDataset、Zarr（alpha）与 DB（HTTP）四类数据源，经有界队列与多 Rust worker 并发供样，图像以 PIL 对象或共享 Rust 存储上的只读 NumPy 视图返回，覆盖 aspect ratio bucketing、crop/resize 等图像 ML 工作负载需求。面向训练图像模型的机器学习开发者，通过 pip 安装。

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

- Rust worker 在 GIL 之外完成 IO 与图像解码，多 worker 并发供样
- 四类数据源（文件/WebDataset/Zarr/DB）均支持有界缓冲、取消与分布式 rank/world-size 设置
- 图像可输出为 PIL 对象或共享存储上的只读 NumPy 视图
- 支持种子化洗牌与磁盘缓存远程读取（LRU 淘汰）

## 适用场景

- 为图像模型训练构建高吞吐数据管道
- 从 S3 上的 Zarr 数组或 WebDataset 分片流式读取训练样本
- 多 rank 分布式训练中做确定性洗牌与缓存复用

## 场景标签

 · 领域:机器学习基础设施/数据加载

## 证据(README 行号)

> L6: A Rust-written data loader which can be used as a python module. Handles several data sources, from local files to w
> L21: The selected source feeds a bounded queue. Multiple Rust workers load samples concurrently into a shared buffer. Py

## 星数曲线

```mermaid
xychart-beta
    title "Photoroom/datago 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-24"]
    y-axis "stars" 127 --> 130
    line [128, 129, 129]
```

2026-11-25 128 → 2026-12-24 129（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bbd9bce40d70` · [字段定义](../../DATASET.md)*
