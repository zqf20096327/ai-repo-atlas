# NVIDIA/auto-ontology

⭐ 21,234 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/NVIDIA/auto-ontology) · 组织维护

**为 agent 生成并托管语义本体层的服务端库**

NVIDIA 开源的 Python 框架：从数据库 schema、元数据与查询历史自动起草本体（概念/映射/关系/指标/血缘/认证六类元素），经专家在 UI 中测试、修订与认证后，通过 MCP 服务器、REST API 与 agent skills 提供给任意 agent 使用，每个回答附带 SQL 与步骤。含 Build/Answer/Evaluate/Exchange 四个工具包，评估模块测量有无本体时模型准确率差异。当前首个用例为 text-to-SQL，需 Postgres+pgvector 存储本体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 schema、键与查询历史自动起草本体，专家认证闭环
- MCP 服务器提供 search_terms、ask_question 等只读工具
- 每条回答返回其 SQL、行数据与执行步骤
- 兼容 Apache Ossie 标准，YAML 导入导出语义模型

## 适用场景

- 为 text-to-SQL agent 提供业务术语到数据表的受治理映射
- 跨多个数据源统一有冲突的业务指标定义
- 在 BIRD 等基准上测量本体带来的准确率提升

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L10: NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query his
> L20: - **Answer:** serve that context to any agent through MCP, the REST API, or
> L132: |Backend|FastAPI (Python 3.12+), LangChain|Text-to-SQL agent, catalog, ontology APIs|3001|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18562 --> 21460
    line [18803, 19020, 19175, 19355, 19466, 19595, 19788, 19906, 19965, 20016, 20076, 20221, 20289, 20436, 20518, 20569, 20627, 20736, 20798, 20871, 20928, 20972, 21009, 21056, 21185, 21219, 21219]
```

2026-12-03 18,803 → 2027-01-02 21,219（+2,416）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `be73b5f8671b` · [字段定义](../../DATASET.md)*
