# megagonlabs/tabulaflow

⭐ 13 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/megagonlabs/tabulaflow) · [官网](https://megagonlabs.github.io/tabulaflow/) · 组织维护

**面向数据分析场景的数据 agent 应用与构建库**

TabulaFlow 是一个开源数据 agent 应用与 Python 库：用户用自然语言描述对数据（SQL/图数据库、文件、Hugging Face 数据集、Wikidata、网页）的查询、可视化或转换需求，agent 只生成查询与可视化规格，由框架负责数据解析、渲染与溯源追踪；提供文本转查询、数据绑定可视化、交互式仪表盘、结构化抽取、行级富化、跨源连接等模式。以 uv 安装的 CLI 工具与分层 Python 库（core/data/output/agents）提供，另含面向文本到 SQL 研究者的基准实验扩展。首次启动需接入模型，也可不带 LLM 直接浏览数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持文本转查询、抽取、行级富化、跨源连接等 6 种数据 agent 模式
- Python 库按 core/data/output/agents 四层组织，含数据连接器与 ChatSession 等构件
- 研究扩展内置 BIRD-SQL、Spider 2.0 等基准加载器、评估指标与实验管线
- 可在无 LLM/无 API key 情况下浏览与查询数据

## 适用场景

- 用自然语言查询并可视化数据库、文件或 Hugging Face 数据集
- 构建不依赖文件与 shell 的数据应用
- 在 BIRD-SQL、Spider 2.0 等基准上运行文本到 SQL 实验并追踪 token 用量与延迟

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L9: TabulaFlow is an open-source data agent application, as well as a library for building data agents.
> L18: Unlike existing coding-agent harnesses that are built around files and the
> L163: TabulaFlow Research extends the main Python library for AI and database researchers working

## 星数曲线

```mermaid
xychart-beta
    title "megagonlabs/tabulaflow 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-26", "2026-12-30"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-12-01 11 → 2026-12-30 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8dd4ad63636e` · [字段定义](../../DATASET.md)*
