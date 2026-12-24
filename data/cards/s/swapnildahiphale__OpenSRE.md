# swapnildahiphale/OpenSRE

⭐ 192 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/swapnildahiphale/OpenSRE) · [官网](https://opensre.in) · 个人维护

**自托管 AI SRE agent：自动调查生产事故并沉淀记忆**

开源 AI SRE 平台，自动调查生产事故、定位根因，并从每次调查中学习。核心机制包括：episodic memory 记忆过往事故与修复方案，Neo4j 知识图谱维护服务依赖与影响面（blast radius），51 个面向 Datadog、Grafana、PagerDuty、Elasticsearch、Kubernetes、AWS 等工具的技能。默认直连 Anthropic，经可选 LiteLLM 代理支持多 provider。通过 Docker Compose（make dev）启动 Postgres、Neo4j、agent 与 Web 控制台，支持 Slack 与 Teams 机器人、Entra SSO 登录。本地 dev 模式为明文 HTTP、无沙箱隔离，仅限 localhost 使用。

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

- 51 个生产技能覆盖 Datadog/Grafana/PagerDuty/K8s/AWS 等工具
- Neo4j episodic memory：调查中途检索过往解决方案
- Web 控制台、Slack 与 Teams 集成、Entra SSO
- Claude Agent SDK 编排 root investigator 与 specialist subagents

## 适用场景

- 凌晨告警触发时自动调查生产事故、给出根因
- 基于服务依赖图谱评估故障影响面
- 在 Slack/Teams 中直接发起事故调查
- 用 Kind 或 EKS 上的 otel-demo 做故障注入端到端测试

## 场景标签

 · 领域:DevOps/SRE 运维自动化

## 证据(README 行号)

> L14: OpenSRE is an open-source AI SRE agent that automatically investigates production incidents, finds root causes, and
> L62: |**51 Production Skills**|Elasticsearch, Datadog, Grafana, PagerDuty, K8s, AWS, Jenkins, Argo CD, and more|

## 星数曲线

```mermaid
xychart-beta
    title "swapnildahiphale/OpenSRE 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-24"]
    y-axis "stars" 184 --> 193
    line [185, 186, 187, 188, 189, 190, 191, 192, 192]
```

2026-11-25 185 → 2026-12-24 192（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `58c8e9fe0913` · [字段定义](../../DATASET.md)*
