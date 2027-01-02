# swapnildahiphale/OpenSRE

⭐ 193 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/swapnildahiphale/OpenSRE) · [官网](https://opensre.in) · 个人维护

**自托管的 AI SRE agent：自动调查生产事故并沉淀记忆**

OpenSRE 是一个开源 AI SRE agent，自动调查生产事故、定位根因，并从每次调查中学习。其机制组合了情节记忆（记录过往事故与修复方案）、Neo4j 知识图谱（服务依赖与爆炸半径）以及 51 个面向 Datadog、Grafana、PagerDuty、Kubernetes、AWS 等工具的技能。默认直连 Anthropic，可通过可选 LiteLLM 代理接入其他模型；提供 Web 控制台与 Slack/Teams 集成，Apache 2.0 许可。本地开发模式为明文 HTTP、无沙箱隔离，仅限 localhost 单团队使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51 个生产技能覆盖 Datadog、Grafana、PagerDuty、Kubernetes、AWS 等
- Neo4j 情节记忆在调查中检索过往解决方案
- Neo4j 知识图谱提供服务拓扑、依赖遍历与爆炸半径
- Web 控制台、Entra SSO、Slack/Teams 集成

## 适用场景

- 生产环境事故的自动根因调查
- 让 agent 记住历史事故的处置方案并在类似事故时复用
- 通过 Slack 或 Teams 直接发起事故调查
- 用 EKS 或 Kind 集群注入故障做端到端演练

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: OpenSRE is an open-source AI SRE agent that automatically investigates production incidents, finds root causes, and
> L48: Requires **Docker Desktop** (or equivalent) running. `make dev` creates the external data volumes if they are missi
> L65: |**Multi-provider LLM**|Direct Anthropic by default; optional LiteLLM for OpenAI, Gemini, and more|

## 星数曲线

```mermaid
xychart-beta
    title "swapnildahiphale/OpenSRE 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-31", "2027-01-02"]
    y-axis "stars" 187 --> 194
    line [188, 189, 190, 191, 192, 193, 193]
```

2026-12-03 188 → 2027-01-02 193（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c77aa21bc459` · [字段定义](../../DATASET.md)*
