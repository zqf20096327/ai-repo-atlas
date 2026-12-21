# NVIDIA/auto-ontology

⭐ 20,627 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/NVIDIA/auto-ontology) · 组织维护

**为 agent 与 LLM 工作流构建语义本体的 Python 库**

NVIDIA 开源的 Python 库：从现有元数据（表结构、query 历史）生成业务概念本体初稿，供专家在 UI 中审核与认证，再通过 MCP、CLI、API 向任意 agent harness 提供上下文。回答阶段以 reasoning model 在 retrieve/run_sql/submit 工具循环中生成带 SQL 与步骤的答案。首个用例为 text-to-SQL；依赖 Docker Compose、uv 与 NVIDIA API key，本体存储于 Postgres 并以 pgvector 做嵌入，可按 Apache Ossie 标准导入导出 YAML。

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

- 从 schema、元数据与 query 历史自动生成本体初稿，专家认证后使用
- 通过 MCP、CLI 与 API 向任意 agent harness 暴露语义上下文
- 每个答案附带 SQL 与生成步骤，支持 CSV 下载与图表
- 兼容 Apache Ossie 开放标准，支持 YAML 导入导出

## 适用场景

- 为企业数据仓库构建受治理的业务指标语义层
- 给 text-to-SQL agent 提供可信的术语定义与 join 路径
- 跨多个存在定义冲突的数据源统一业务概念口径
- 在专家认证前用真实问题验证本体草稿

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L8: NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query hist
> L19: - **Expose:** serve context to any agent harness through MCP, CLI, and API.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 13524 --> 21272
    line [14169, 14339, 14666, 14931, 15031, 15672, 16705, 17673, 18260, 18803, 19020, 19175, 19355, 19466, 19595, 19788, 19906, 19965, 20016, 20076, 20221, 20289, 20436, 20518, 20569, 20627]
```

2026-11-22 14,169 → 2026-12-21 20,627（+6,458）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e059413fb84a` · [字段定义](../../DATASET.md)*
