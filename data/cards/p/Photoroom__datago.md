# Photoroom/datago

⭐ 129 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Photoroom/datago) · 组织维护

**给 Python 图像 ML 训练管线的 Rust 并行数据加载器**

以 Python 模块形式使用的 Rust 数据加载器，在 GIL 之外完成逐样本 IO、jpg/png 解反序列化、可选图像对齐处理与序列化。支持本地文件、WebDataset、HTTP 数据栈（dataroom）与 Zarr（本地/S3）四类数据源，经有界队列由多个 Rust worker 并发供样，图像以 PIL 对象或共享 Rust 存储上的只读 NumPy 视图返回。支持宽高比分桶、裁剪缩放、分布式 rank/world-size 读取、磁盘缓存与取消/超时语义；README 未涉及模型训练或推理本身。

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

- Rust 多 worker 有界队列供样，读取在 GIL 之外进行
- 图像可输出 PIL 对象或只读 NumPy 视图，并提供 torch 配合说明
- 四类数据源支持有界缓冲、取消、超时与分布式 rank/world-size 设置
- 提供 cache_dir/cache_max_bytes 的远程读取磁盘缓存（LRU 淘汰）

## 适用场景

- 为图像模型训练构建高吞吐 IterableDataset
- 从 WebDataset/S3 Zarr 等远程源流式读取训练样本
- 多机分布式训练中按 rank 切分数据读取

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ace9b8af6052` · [字段定义](../../DATASET.md)*
