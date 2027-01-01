# swapnildahiphale/OpenSRE

⭐ 193 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/swapnildahiphale/OpenSRE) · [官网](https://opensre.in) · 个人维护

**自托管 AI SRE 代理：自动调查生产事故并记忆历史**

OpenSRE 是一个开源 AI SRE 代理平台，自动调查生产事故、定位根因，并从每次调查中学习。核心机制包括情景记忆（记录过往事故与解决方案）、Neo4j 知识图谱（服务依赖与爆炸半径分析）以及 51 个生产技能（对接 Datadog、Grafana、PagerDuty、Kubernetes、AWS 等工具）。默认直连 Anthropic，可通过可选 LiteLLM 代理切换其他提供方；提供 Web 控制台、Slack 与 Teams 集成、Entra SSO 登录。本地开发模式为明文 HTTP 且无沙箱隔离，README 明确提示仅限 localhost 使用，对外暴露前需按安全清单加固。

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

- 51 个生产技能对接 Datadog、Grafana、PagerDuty、Elasticsearch、Kubernetes、AWS 等
- Neo4j 情景记忆与知识图谱：检索过往解决方案并分析服务依赖与爆炸半径
- Web 控制台、Slack/Teams 集成与 Entra SSO 登录
- EKS/Kind 环境下通过 otel-demo 故障注入做端到端调查测试

## 适用场景

- 生产事故自动调查与根因定位
- 从 Slack 或 Teams 直接触发事故调查
- 复用历史事故记忆中的处置方案
- 在 Kubernetes 集群中做故障注入诊断演练

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: OpenSRE is an open-source AI SRE agent that automatically investigates production incidents, finds root causes, and
> L48: Requires **Docker Desktop** (or equivalent) running. `make dev` creates the external data volumes if they are missi

## 星数曲线

```mermaid
xychart-beta
    title "swapnildahiphale/OpenSRE 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-31", "2027-01-01"]
    y-axis "stars" 187 --> 194
    line [188, 189, 190, 191, 192, 193, 193]
```

2026-12-02 188 → 2027-01-01 193（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `8bd6ace1ef2c` · [字段定义](../../DATASET.md)*
