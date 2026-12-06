# invana/invana

⭐ 183 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/invana/invana) · [官网](https://invana.io/invana/) · 组织维护

**治理型知识图谱平台：让人与 AI agent 在统一规则下工作**

Invana 是一个开源（beta）的知识图谱治理平台：连接多种数据源，用本体编辑器建模（支持 LinkML/OWL/SHACL/RDF 导入导出与一致性修复），人机在同一套规则下读写。助手以纯语言提问生成最多 12 个实时查询面板的看板，所有写入走'提案-人工接受'流程；字段可通过 guardrails 掩码或阻止外发。内置 LLM 调用、工具调用的全链路追踪与用量统计，支持 OpenTelemetry 导出。运行接口包括 Studio Web 应用、REST API、CLI 与 Python SDK（🟡）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 Neo4j/Memgraph/ArcadeDB/JanusGraph/TinkerGraph 五种图数据库，可扩展自有连接器
- 助手提案制写入：每步需人工接受，guardrails 可按属性/通配符/标签掩码字段
- 全链路 LLM/工具/查询追踪，按人、连接、模型统计用量，支持 OpenTelemetry
- 本体编辑器带版本与 diff，能检测并修复数据漂移

## 适用场景

- 把企业多源数据统一到一个受治理的知识图谱上供人和 agent 查询
- 需要字段级掩码和人工审批流程的 assistant 数据访问控制
- 追踪和统计团队对各类 LLM 的调用与 token 用量
- 用本体建模并检测数据与模型的漂移

## 场景标签

`知识图谱` `LLM 可观测性` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: **The ontology-governed operating system for humans and AI agents.**
> L44: - **Every LLM call, tool call and query is traced**
> L70: |LLM provider|Anthropic|Anthropic API|built in|

## 星数曲线

```mermaid
xychart-beta
    title "invana/invana 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 182 --> 184
    line [183, 183]
```

2026-12-03 183 → 2026-12-06 183（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9f7b8afc20d3` · [字段定义](../../DATASET.md)*
