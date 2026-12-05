# invana/invana

⭐ 183 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/invana/invana) · [官网](https://invana.io/invana/) · 组织维护

**为人和 AI 代理提供本体治理知识图谱的决策平台**

Invana 是一个以本体治理为核心的知识图谱平台：连接多种数据源建模为图，人和 AI 助手在同一套规则下访问。内置治理式 AI 访问（Worlds 范围限定、Guardrails 字段掩码、助手只提议不写入）、支持五种图数据库的本体编辑器（导入导出 LinkLink/OWL/SHACL/RDF）、自然语言生成实时面板的助手，以及每次 LLM/工具/查询调用的追踪与 OpenTelemetry 观测。目前为 beta，尚无正式发布版本，需从源码以 Docker Compose + make 运行开发栈。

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

- Guardrails 按属性/通配符/标签掩码字段，查询、记录、面板统一执行规则
- 助手只提议不写入，每步需人工接受
- 支持 Neo4j、Memgraph、ArcadeDB、JanusGraph、TinkerGraph 五种图数据库，Cypher/Gremlin 双语言编译
- LLM 调用、工具调用全链路 trace，含 per-person/per-model 用量统计

## 适用场景

- 将多源数据整合到统一知识图谱并治理 AI 访问权限
- 通过自然语言提问生成交互式实时数据看板
- 对助手访问做字段级脱敏与审计追踪
- 编辑并发布本体模型，检测数据漂移并修复

## 场景标签

`知识图谱` `LLM 可观测性` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **The ontology-governed operating system for humans and AI agents.**
> L44: - **Every LLM call, tool call and query is traced**
> L70: |LLM provider|Anthropic|Anthropic API|built in|

## 星数曲线

```mermaid
xychart-beta
    title "invana/invana 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 182 --> 184
    line [183, 183]
```

2026-12-03 183 → 2026-12-05 183（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1c41c42c7f9f` · [字段定义](../../DATASET.md)*
