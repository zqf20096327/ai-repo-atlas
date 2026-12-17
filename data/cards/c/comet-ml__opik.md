# comet-ml/opik

⭐ 23,639 · Java · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/comet-ml/opik) · [官网](https://www.comet.com/docs/opik/) · 组织维护 · 中文 README

**为 LLM 应用与 Agent 团队提供追踪、评测与生产监控的开源平台**

由 Comet 开发的开源 LLM 可观测性与评测平台，覆盖从开发期第一条 trace 到生产监控的生命周期：LLM 调用与多步 Agent 的追踪树、数据集与实验管理、LLM-as-a-judge 指标（幻觉检测、审核、RAG 评估）、提示词与 Agent 优化 SDK、在线评估规则仪表盘及 PyTest CI/CD 集成。Apache-2.0 许可，平台后端与 Web 应用可完整自托管，也可使用 Comet 云服务；宣称设计规模为每日 4000 万条以上 trace。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 93,165 位贡献者
- 涨星:近 1 天 **+35**(自 20261016 起算)
- 安装:pypi 包 `opik` 月下载 1,741,711
- 平台:— · 协议:MCP / OLLAMA

## 能力要点

- LLM 调用与多步 Agent 的 trace 树记录，含工具调用与检索步骤
- 数据集/实验 + LLM-as-a-judge 指标（幻觉检测、Answer Relevance、Context Precision）
- PyTest 集成实现每次提交时的 LLM 流水线评测
- Python/TypeScript SDK 与 REST API，任意 OpenTelemetry SDK 语言可发送 trace

## 适用场景

- 在自有基础设施中自托管 LLM 应用的观测与评测平台
- 为 RAG 系统建立幻觉检测与回答相关性评估
- 在 CI/CD 流水线中对 LLM 流水线做回归测试
- 对生产环境的 trace 量、token 用量与反馈分数做持续监控

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10:  Opik is the open-source LLM observability and evaluation platform for AI agent tracing, LLM evaluation, prompt man
> L33: - **AI Agent Tracing & Observability**: Deep tracing of LLM calls, conversation logging, and agent activity, with f
> L59: **Who it's for:** ML engineers building LLM-powered agents, AI teams moving from prototype to production, and engin

## 星数曲线

```mermaid
xychart-beta
    title "comet-ml/opik 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 23427 --> 23658
    line [23446, 23452, 23456, 23476, 23482, 23487, 23492, 23513, 23517, 23523, 23521, 23528, 23532, 23542, 23561, 23569, 23573, 23575, 23580, 23600, 23605, 23606, 23610, 23618, 23628, 23639]
```

2026-11-18 23,446 → 2026-12-17 23,639（+193）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `1af909d3efda` · [字段定义](../../DATASET.md)*
