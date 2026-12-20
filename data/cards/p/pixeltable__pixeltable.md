# pixeltable/pixeltable

⭐ 1,674 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/pixeltable/pixeltable) · [官网](https://www.pixeltable.com) · 组织维护

**面向 GenAI/ML 应用的数据库与编排系统**

Pixeltable 以 Python/TypeScript 类声明定义数据表，将模型推理调用与媒体变换作为计算列，数据到达时自动运行并存结果，经 FastAPI 路由以 API 端点对外提供服务。本地运行于自带 PostgreSQL 实例，另有同代码的云托管版。内置对多家推理服务商与 Hugging Face 模型类的集成、视频/音频/图像/文档处理功能与嵌入索引，配合 CLI 完成建表与服务启停。需要 Python 3.11+ 及 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型推理与媒体变换作为计算列纳入表 schema，自动物化视图与嵌入索引同步
- 预置多家推理服务商及 Hugging Face 模型类的集成
- Python 与 TypeScript SDK，CLI 管理 schema 与服务
- 内置文档分块、视频/音频分割、帧提取，无需独立向量库

## 适用场景

- 搭建视频/PDF/图像检索的后端服务
- 为生成式 AI 应用（对话文档、带工具与记忆的 agent）提供数据后端
- ML 数据集整理与模型/prompt 评测
- 管理带版本的 PyTorch 训练集

## 场景标签

`模型评测` `RAG` `图像视频处理` `多模态` · 领域:评测与运维

## 证据(README 行号)

> L19: Declare your tables as Python classes, with model calls and media transformations as computed columns. Pixeltable
> L40:  Python
> L50: **Integrations for all popular inference providers and Hugging Face models**\

## 星数曲线

```mermaid
xychart-beta
    title "pixeltable/pixeltable 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1662 --> 1675
    line [1663, 1664, 1666, 1667, 1668, 1669, 1670, 1671, 1670, 1671, 1673, 1674, 1674]
```

2026-11-21 1,663 → 2026-12-20 1,674（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9b5b9783173c` · [字段定义](../../DATASET.md)*
