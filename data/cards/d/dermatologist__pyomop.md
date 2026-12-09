# dermatologist/pyomop

⭐ 69 · Python · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/dermatologist/pyomop) · [官网](https://nuchange.ca/2025/08/vibe-coding-fhir-to-omop-cdm.html?github) · 个人维护

**OMOP 临床数据模型 Python 管理库，支持自然语言查询与 MCP**

面向处理 OHDSI OMOP 通用数据模型（CDM v5.4/v6）的 Python 开发者与医疗数据研究者，基于 SQLAlchemy 与 pandas 提供：空 CDM 架构创建、术语查表与层级遍历、FHIR Bulk Export NDJSON 导入并做词汇对齐、Eunomia 样例数据集导入、QueryLibrary 一行执行，以及 PyHealth/PatientLevelPrediction 可用的导出格式。AI 相关能力包括：自然语言生成并执行 SQL（需 pip install pyomop[llm]）、内置 MCP server（stdio/HTTP 两种传输）供 Claude/Copilot 等客户端调用建库、查表、校验与执行 SQL；另提供 Agent 辅助 ETL 与 npx 安装的 mapping 生成技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言提问自动生成并执行 SQL（可选 llm extra）
- 内置 MCP server，暴露 create_cdm/run_sql/check_sql 等 8 个工具
- FHIR Bulk Export NDJSON 导入 OMOP CDM 并做词汇对齐
- 支持 SQLite/PostgreSQL/MySQL，环境变量统一配置连接

## 适用场景

- 为研究快速创建 OMOP CDM 空库并导入 FHIR 数据
- 用自然语言查询 OMOP 数据库而不写 SQL
- 通过 MCP 在 Claude/Copilot 中对话式探索临床数据
- 导出数据接入 PyHealth 或 R 的机器学习管线

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L23: pyomop bridges this gap by providing Python-native tools for the OHDSI OMOP Common Data Model (CDM) v5.4/v6. Built 
> L29: |🤖 **LLM-Powered Queries**|Ask questions in natural language and get SQL queries executed automatically. No SQL kno
> L131: pyomop includes an MCP (Model Context Protocol) server that exposes tools for interacting with OMOP CDM databases.

## 星数曲线

```mermaid
xychart-beta
    title "dermatologist/pyomop 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-25", "2026-12-09"]
    y-axis "stars" 66 --> 70
    line [67, 68, 69, 69]
```

2026-11-10 67 → 2026-12-09 69（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8a9838419d01` · [字段定义](../../DATASET.md)*
