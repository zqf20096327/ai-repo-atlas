# swapnildahiphale/OpenSRE

⭐ 188 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/swapnildahiphale/OpenSRE) · [官网](https://opensre.in) · 个人维护

**自托管 AI SRE agent：自动调查生产事故并积累经验记忆**

OpenSRE 是一个开源 AI SRE agent，自动调查生产事故、定位根因并从每次调查中学习。核心机制包括：Neo4j 情景记忆（回忆过往事故与解决方案）、服务依赖知识图谱（判断爆炸半径）、51 个面向 Datadog/Grafana/PagerDuty/Kubernetes/AWS 等工具的技能。默认直连 Anthropic，经可选 LiteLLM 代理支持多提供商。需 Docker 运行，本地开发模式仅供 localhost 使用，暴露到网络前需按 SECURITY.md 加固。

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

- 51 个生产技能接入 Datadog、Grafana、PagerDuty、Elasticsearch、Kubernetes、AWS 等
- Neo4j 情景记忆与知识图谱，调查中通过 memory-search 调取过往方案
- Web 控制台、Slack 与 Microsoft Teams 集成、Entra SSO 登录
- 基于 Claude Agent SDK 的调查编排（root investigator → specialist subagents）

## 适用场景

- 自动调查生产事故并生成根因分析
- 利用历史事故记忆复用既往处理方案
- 从 Slack 或 Teams 中直接触发事故调查
- 通过 EKS/Kind 集群注入故障做端到端演练

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: OpenSRE is an open-source AI SRE agent that automatically investigates production incidents, finds root causes, and
> L48: Requires **Docker Desktop** (or equivalent) running. `make dev` creates the external data volumes if they are missi

## 星数曲线

```mermaid
xychart-beta
    title "swapnildahiphale/OpenSRE 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-05"]
    y-axis "stars" 166 --> 190
    line [172, 168, 178, 179, 180, 181, 182, 183, 184, 185, 186, 187, 188, 188]
```

2026-11-02 172 → 2026-12-05 188（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `69102246ec33` · [字段定义](../../DATASET.md)*
