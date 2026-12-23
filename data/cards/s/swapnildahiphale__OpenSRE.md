# swapnildahiphale/OpenSRE

⭐ 192 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/swapnildahiphale/OpenSRE) · [官网](https://opensre.in) · 个人维护

**自托管 AI SRE agent：自动调查生产事故并沉淀记忆**

面向 SRE 团队的自托管开源事故调查 agent：事故触发后自动调查并给出根因，结合情景记忆（Neo4j 中记录既往事故与解决方案）与服务依赖知识图谱（依赖遍历、爆炸半径），内含 51 个对接 Datadog、Grafana、PagerDuty、Elasticsearch、Kubernetes、AWS 等工具的技能。默认直连 Anthropic，可经 LiteLLM 代理接入其他提供商；提供 Web 控制台与 Slack/Teams 集成，依赖 Docker 运行，本地开发模式不适用于生产暴露。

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

- 51 个生产技能对接 Datadog/Grafana/PagerDuty/K8s/AWS 等
- Neo4j 情景记忆在调查中调取既往解决方案（memory-search）
- Neo4j 知识图谱映射服务依赖与爆炸半径
- Web 控制台 + Slack/Teams 机器人 + Entra SSO 登录

## 适用场景

- 3am 告警触发后让 agent 自动调查生产事故并给出根因
- 在调查中复用团队既往同类事故的处理方案
- 从 Slack 或 Teams 直接发起事故调查
- 用 EKS 或 Kind 集群加 otel-demo 做端到端故障注入演练

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L14: OpenSRE is an open-source AI SRE agent that automatically investigates production incidents, finds root causes, and
> L48: Requires **Docker Desktop** (or equivalent) running. `make dev` creates the external data volumes if they are missi

## 星数曲线

```mermaid
xychart-beta
    title "swapnildahiphale/OpenSRE 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-23"]
    y-axis "stars" 183 --> 193
    line [184, 185, 186, 187, 188, 189, 190, 191, 192, 192]
```

2026-11-24 184 → 2026-12-23 192（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b1b3d6180908` · [字段定义](../../DATASET.md)*
