# NVIDIA/auto-ontology

⭐ 19,788 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/NVIDIA/auto-ontology) · 组织维护

**给 agent 构建语义本体层的 Python 库，支撑可解释的数据问答**

NVIDIA 开源的 Python 库：从现有上下文（表结构、元数据、查询历史）生成企业本体初稿，经专家认证后通过 MCP、CLI 和 API 提供给任意 agent harness 使用。首个用例为 text-to-SQL：agent 通过 retrieve/run_sql/submit 工具循环回答业务问题，每个答案附带 SQL 与生成步骤供核验。生成阶段由模型起草、人工认证修正；支持导出为 Apache Ossie YAML 格式。README 说明结构化数据分析是首个用例，后续扩展至非结构化数据。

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

- 从 schema、元数据与查询历史自动生成本体初稿，专家认证后使用
- 通过 MCP、CLI 与 API 向 agent harness 提供语义上下文
- 答案附带 SQL 与推理步骤，支持答案可回答性检查（check_answerable）
- 兼容 Apache Ossie 语义模型交换标准，可导入导出 YAML

## 适用场景

- 为企业数据仓库搭建 text-to-SQL 问答的语义层
- 让 agent 用业务术语查询并返回可核验的 SQL
- 跨系统统一指标与业务概念的定义

## 场景标签

`数据分析` `知识图谱` · 领域:效率与自动化

## 证据(README 行号)

> L8: NVIDIA Auto Ontology is an open library that drafts an ontology from existing context (schemas, metadata, query hist
> L19: - **Expose:** serve context to any agent harness through MCP, CLI, and API.

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/auto-ontology 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 11446 --> 20546
    line [12204, 12523, 12799, 13002, 13310, 13620, 13795, 13949, 14050, 14169, 14339, 14666, 14931, 15031, 15672, 16705, 17673, 18260, 18803, 19020, 19175, 19355, 19466, 19595, 19788, 19788]
```

2026-11-12 12,204 → 2026-12-11 19,788（+7,584）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `796d2bb1eba5` · [字段定义](../../DATASET.md)*
