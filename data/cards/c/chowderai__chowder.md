# chowderai/chowder

⭐ 54 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/chowderai/chowder) · [官网](https://www.chowder.ai) · 组织维护

**AI 原生 SQL 引擎：对多模态数据直接跑含 AI 推理的分析查询**

用 Rust 编写、基于 Apache Arrow 与 Apache DataFusion 的 SQL 引擎，核心机制是把 AI 推理纳入查询计划：read_documents/images/videos/audio/mcap 等表函数把 PDF、图像、视频、音频、机器人日志等读成行，infer() 按提示返回带字段级置信度的 BOOLEAN/STRUCT/ARRAY/ENUM 类型结果，embed() 在共享向量空间嵌入文本与图像，并提供 neighbors/clusterize/sim 等向量列函数。可从本地磁盘、Hugging Face、S3、GCS、Azure 与 HTTPS 直接读取数据，无需迁移。提供 Python 包与 CLI，内置本地 MCP server 供 AI agent 调用查询。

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

- infer() 在 SQL 查询计划内运行推理，返回带置信度的原生 SQL 类型
- 表函数直接读取 PDF/图像/视频/音频/MCAP/Parquet/JSON/CSV 为 SQL 行
- embed() 在共享向量空间嵌入文本与图像，配套 neighbors/clusterize/sim 向量函数
- 内置本地 MCP server，供 AI agent 以本地文件权限执行 SQL

## 适用场景

- 用 SQL 对成批 PDF、图像、音视频做多模态分析
- 在查询中对文本和图像做推理、嵌入与相似度检索
- 直接查询本地或 S3/GCS/Azure/Hugging Face 上的数据而不迁移
- 让 AI agent 通过 MCP 用本地凭据执行数据查询

## 场景标签

`多模态` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L15: Chowder is an AI-native SQL engine for multimodal data analytics.
> L17: Run SQL on documents, text, images, video, audio, and more. AI inference is part of the query plan.
> L128: - AI is part of the query plan — Inference returns native SQL types you can filter, join, and aggregate. Chowder o

## 星数曲线

```mermaid
xychart-beta
    title "chowderai/chowder 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4 --> 58
    line [8, 24, 25, 26, 31, 42, 43, 45, 47, 48, 49, 50, 51, 53, 54, 54]
```

2026-12-04 8 → 2026-12-25 54（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `66e00bd75625` · [字段定义](../../DATASET.md)*
