# comet-ml/opik

⭐ 23,697 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/comet-ml/opik) · [官网](https://www.comet.com/docs/opik/) · 组织维护 · 中文 README

**给 LLM 应用与 AI Agent 团队的开源可观测与评测平台**

由 Comet 开发的开源 LLM 可观测性与评测平台，覆盖开发到生产的完整生命周期：提供 LLM 调用与多步 Agent 的深度追踪、基于数据集/实验/LLM-as-a-judge 的评测（幻觉检测、审核、RAG 评估）、提示词管理与 Playground、Agent Optimizer 优化器、Guardrails 以及在线评测规则的生产监控。全平台（含服务端与 Web 应用）按 Apache-2.0 许可发布，可自托管；客户端提供 Python/TypeScript SDK、REST API 与 OpenTelemetry 支持，宣称支持每天 40M+ 追踪规模。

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

- 全平台 Apache-2.0，服务端与 Web 应用均可自托管，数据不出本地环境
- 多步 Agent 追踪：LLM 调用、工具执行、检索步骤的完整 trace 树
- 数据集+实验+LLM-as-a-judge 的评测体系，并可通过 PyTest 集成进 CI/CD
- 通过 uvx opik mcp configure 将 Claude Code/Cursor 等编码 Agent 接入读取追踪与评分

## 适用场景

- 追踪与调试多步 Agent 和 RAG 管线的 LLM 调用链
- 用数据集与 LLM-as-a-judge 指标自动化评估 LLM 应用
- 在生产环境监控追踪量、token 用量与在线评测规则
- 在自有基础设施中自托管 LLM 可观测平台以控制数据边界

## 场景标签

`LLM 可观测性` `模型评测` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10:  Opik is the open-source LLM observability and evaluation platform for AI agent tracing, LLM evaluation, prompt man
> L31: Opik covers the full LLM application lifecycle, from the first trace in development to production monitoring, for t
> L59: **Who it's for:** ML engineers building LLM-powered agents, AI teams moving from prototype to production, and engin

## 星数曲线

```mermaid
xychart-beta
    title "comet-ml/opik 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 23472 --> 23717
    line [23492, 23513, 23517, 23523, 23521, 23528, 23532, 23542, 23561, 23569, 23573, 23575, 23580, 23600, 23605, 23606, 23610, 23618, 23628, 23639, 23653, 23662, 23670, 23685, 23688, 23694, 23697]
```

2026-11-25 23,492 → 2026-12-24 23,697（+205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `54b478f72c71` · [字段定义](../../DATASET.md)*
