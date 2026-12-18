# chowderai/chowder

⭐ 49 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/chowderai/chowder) · [官网](https://www.chowder.ai) · 组织维护

**面向多模态数据分析的 AI 原生 SQL 引擎**

用 SQL 直接查询文档、文本、图像、视频、音频等多模态数据，AI 推理作为查询计划的一部分执行：infer() 返回原生 SQL 类型并附字段级置信度，embed() 在共享向量空间嵌入文本与图像，另提供 neighbors、clusterize、tokens 等列函数。核心引擎用 Rust 编写，基于 Apache Arrow 与 Apache DataFusion，可本地运行（Apple Silicon/NVIDIA GPU 加速），也可将推理计算卸载到 Chowder Cloud。提供 Python 包与 CLI，并内置本地 MCP 服务器供 AI agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- infer() 推理结果为原生 SQL 类型，可过滤、join、聚合，含字段级置信度
- read_documents/read_images/read_videos/read_audio 等表函数读取多模态数据
- embed() 在共享向量空间嵌入文本与图像，支持最近邻与聚类函数
- 内置本地 MCP server，AI agent 可通过本地文件系统凭证执行 SQL

## 适用场景

- 用 SQL 批量解析 PDF 并对每页做问答式判断
- 对图像与文本做嵌入并做相似度检索/聚类
- 从 S3/GCS/Azure/Hugging Face 直接查询多模态数据集
- 让 AI agent 通过 MCP 用本地凭证运行分析查询

## 场景标签

`数据分析` `多模态` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L15: Chowder is an AI-native SQL engine for multimodal data analytics.
> L17: Run SQL on documents, text, images, video, audio, and more. AI inference is part of the query plan.
> L128: - AI is part of the query plan — Inference returns native SQL types you can filter, join, and aggregate. Chowder o

## 星数曲线

```mermaid
xychart-beta
    title "chowderai/chowder 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18"]
    y-axis "stars" 4 --> 53
    line [8, 24, 25, 26, 31, 42, 43, 45, 47, 48, 49]
```

2026-12-04 8 → 2026-12-18 49（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `109c1a71ea35` · [字段定义](../../DATASET.md)*
