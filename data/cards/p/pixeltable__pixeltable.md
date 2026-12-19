# pixeltable/pixeltable

⭐ 1,674 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/pixeltable/pixeltable) · [官网](https://www.pixeltable.com) · 组织维护

**面向生成式 AI 应用的数据库与编排系统**

以 Python 类声明表结构，将模型调用与媒体转换定义为计算列，数据到达时自动执行并存储结果，通过 HTTP 提供服务。本地运行于自带的 PostgreSQL 实例，另提供托管版云服务。内置 Anthropic、OpenAI 等 20 余家推理提供商集成及大量 Hugging Face 模型类，覆盖视频/音频/图像/文档列类型，提供物化视图、嵌入索引、CLI 与 Python/TypeScript SDK。要求 Python 3.11+，部分示例需 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 计算列机制：模型推理与媒体转换作为表 schema 的一部分自动执行
- 物化视图与嵌入索引自动同步，无需独立向量库
- 内置 20+ 推理提供商集成与 Hugging Face 模型类
- CLI 从单个源文件创建表结构并启停 HTTP 服务

## 适用场景

- 为文档问答与带工具/记忆的 agent 搭建后端
- 构建支持文本检索视频帧与转录的视频库搜索服务
- 对 PDF/图像集合建立带页码与切片索引的检索系统
- 用 LLM 评判做模型与 prompt 评测、生成合成微调数据

## 场景标签

`模型评测` `文档问答` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L3: # Pixeltable: a database and orchestration system for generative AI and ML
> L19: Declare your tables as Python classes, with model calls and media transformations as computed columns. Pixeltable
> L42:  What is Pixeltable. Multi-user, transactional database management system: tables, transactions, atomicity and quer

## 星数曲线

```mermaid
xychart-beta
    title "pixeltable/pixeltable 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1662 --> 1675
    line [1664, 1663, 1664, 1666, 1667, 1668, 1669, 1670, 1671, 1670, 1671, 1673, 1674]
```

2026-11-20 1,664 → 2026-12-19 1,674（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a3b6459fffb5` · [字段定义](../../DATASET.md)*
