# NVIDIA/auto-ontology

⭐ 19,595 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/NVIDIA/auto-ontology) · 组织维护

**从元数据自动构建本体层，为 agent 提供可信业务语义与 SQL 溯源**

NVIDIA 出品的 Python 库：从 schema、元数据与查询历史生成企业本体初稿（概念、映射、关系、指标、血缘、认证六类元素），经专家在 UI/API 中校验认证后，通过 MCP、CLI 和 API 供任意 agent harness 调用。回答阶段 agent 按检索→SQL 校验→提交的工具循环运行，每条答案附带 SQL 与生成步骤；不含广告数据等问题会先做 answerability 检查。首个用例是 text-to-SQL，Quickstart 用 Docker Compose 加载微软示例数据库运行完整技术栈。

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

- 从 schema/元数据/查询历史自动生成本体初稿，含 PII 标记与 pgvector 嵌入
- 通过 MCP、CLI、API 向任意 agent harness 提供语义上下文
- 答案附带 SQL 与步骤，支持 check_answerable 覆盖度检查
- 兼容 Apache Ossie 开放标准，可导入导出 Ossie YAML

## 适用场景

- 为企业数据仓库构建受治理的 text-to-SQL 语义层
- 让 agent 用业务术语提问并路由到正确的数据源
- 多来源定义冲突时统一指标口径与血缘追溯

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query hist
> L19: - **Expose:** serve context to any agent harness through MCP, CLI, and API.
> L36: This runs Auto Ontology with Docker Compose against Wide World Importers,

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 21402
    line [102, 10212, 11798, 12204, 12523, 12799, 13002, 13310, 13620, 13795, 13949, 14050, 14169, 14339, 14666, 14931, 15031, 15672, 16705, 17673, 18260, 18803, 19020, 19175, 19355, 19466, 19466]
```

2026-11-07 102 → 2026-12-08 19,466（+19,364）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `4ee826ff3718` · [字段定义](../../DATASET.md)*
