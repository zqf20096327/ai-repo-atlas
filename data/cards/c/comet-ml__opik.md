# comet-ml/opik

⭐ 23,575 · Java · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/comet-ml/opik) · [官网](https://www.comet.com/docs/opik/) · 组织维护 · 中文 README

**LLM 应用与 Agent 的可观测、评测与监控平台**

Comet 出品的开源 LLM 可观测与评测平台，覆盖开发到生产的完整链路：Agent 追踪（多步调用与工具调用的 trace 树）、数据集与实验管理、LLM-as-a-judge 指标（幻觉检测、审核、RAG 评估）、提示词管理与 Playground、生产仪表盘与在线评估规则、CI/CD 集成（PyTest）。提供 Python/TypeScript SDK 及 REST API，任何有 OpenTelemetry SDK 的语言均可接入。Apache-2.0 许可，支持云端与自托管（Docker Compose/Kubernetes+Helm），后端完整包含在仓库内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 93,165 位贡献者
- 涨星:近 1 天 **+35**(自 20261016 起算)
- 安装:pypi 包 `opik` 月下载 1,741,711
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- 多步 Agent 追踪：LLM 调用、工具执行、检索步骤的完整 trace 树
- LLM-as-a-judge 评测：幻觉检测、审核、RAG 相关性/上下文精度指标
- 丰富框架集成（LangChain、Autogen、CrewAI、Dify 等）与 OpenTelemetry 一等支持
- 自托管完整平台（含服务端与 Web 应用），Apache-2.0 无商业许可限制

## 适用场景

- 追踪与调试多步 LLM Agent 与 RAG 流水线的调用链
- 用数据集和 LLM-as-a-judge 自动评测 LLM 应用质量
- 在生产环境监控 trace 量、token 用量与用户反馈
- 将 LLM 管道评估纳入每次提交的 CI/CD 流程

## 场景标签

`LLM 可观测性` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Opik is the open-source LLM observability and evaluation platform for AI agent tracing, LLM evaluation, prompt man
> L33: - **AI Agent Tracing & Observability**: Deep tracing of LLM calls, conversation logging, and agent activity, with f
> L59: **Who it's for:** ML engineers building LLM-powered agents, AI teams moving from prototype to production, and engin

## 星数曲线

```mermaid
xychart-beta
    title "comet-ml/opik 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 22812 --> 23644
    line [22881, 23260, 23312, 23346, 23366, 23395, 23415, 23437, 23444, 23446, 23452, 23456, 23476, 23482, 23487, 23492, 23513, 23517, 23523, 23521, 23528, 23532, 23542, 23561, 23569, 23573, 23575]
```

2026-11-07 22,881 → 2026-12-07 23,575（+694）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `6a40ae6ba8cd` · [字段定义](../../DATASET.md)*
