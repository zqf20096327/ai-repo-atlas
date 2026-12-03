# NVIDIA/auto-ontology

⭐ 18,803 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/NVIDIA/auto-ontology) · 组织维护

**从企业数据自动起草本体，为 LLM/agent 提供可校验的语义层**

NVIDIA 开源的 Python 框架，从现有 schema、元数据与查询历史自动生成本体（ontology）初稿，经专家认证后通过 MCP、CLI 与 API 向任意 agent harness 提供业务概念、映射、关系、指标与血缘。核心机制为两阶段流程：生成（catalog 摄取、外键推断、pgvector 嵌入、语义编译）与回答（retrieve/run_sql/submit 工具循环，每个答案附 SQL 与步骤）。首个用例为 text-to-SQL，需要 Docker Compose v2、uv 与 NVIDIA API key。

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

- 从 schema、元数据与查询历史自动生成本体初稿，专家认证后复用
- 通过 MCP、CLI 与 API 将语义上下文暴露给任意 agent harness
- 回答附 SQL 与执行步骤，支持 check_answerable 可答性检查
- 兼容 Apache Ossie 标准导入导出语义模型

## 适用场景

- 企业 text-to-SQL 场景中统一指标口径与业务术语
- 多源数据存在定义冲突时给 agent 提供受治理的语义上下文
- 用真实问题验证并认证本体草稿后再交由 agent 使用

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L8: NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query hist
> L19: - **Expose:** serve context to any agent harness through MCP, CLI, and API.
> L219: |MCP server|FastMCP|Read-only agent tools over the public API|3003|

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology 星数(近 26 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 0 --> 20673
    line [595, 653, 673, 691, 102, 10212, 11798, 12204, 12523, 12799, 13002, 13310, 13620, 13795, 13949, 14050, 14169, 14339, 14666, 14931, 15031, 15672, 16705, 17673, 18260, 18803]
```

2026-10-30 595 → 2026-12-03 18,803（+18,208）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `71cf1c3efdb2` · [字段定义](../../DATASET.md)*
