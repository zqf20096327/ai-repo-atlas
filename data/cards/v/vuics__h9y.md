# vuics/h9y

⭐ 38 · JavaScript · NOASSERTION · 推送 2026-11-25 · [GitHub](https://github.com/vuics/h9y) · [官网](https://h9y.ai) · 组织维护

**自托管多用户联邦式 AI Agent 操作系统**

以操作系统类比组织的 Agent 运行平台：每个 Agent 是一个 XMPP 账户，具备身份、记忆与消息历史，可与人和其他实例上的 Agent 通信，各组织数据留在自有基础设施。运行时由 worker 容器基于 Redis 锁与心跳调度，支持故障转移、消息驱动循环执行与可视化 agentic maps；内置 25+ Agent 原型、20+ 模型接入、15+ 消息渠道桥接。提供 standalone Docker 容器、Docker Compose、Kubernetes 与 Cloud 四种部署方式，AGPL-3.0 开源，另有 Apache-2.0-NC 与商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 XMPP S2S 联邦的跨实例 Agent 通信，历史仅存于相关实例
- Redis 锁+心跳的 worker 调度与故障转移运行时
- 25+ 可组合、JSON 可移植的 Agent 原型（RAG、BrowserUse、ComputerUse 等）
- 20+ 模型提供商与 15+ 消息渠道桥接

## 适用场景

- 自托管多用户多 Agent 平台并保留数据主权
- 跨组织的 Agent 互操作与协作
- 可视化编排多 Agent 工作流

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The open-source operating system for AI agents — multi-user, federated, and self-hosted.**
> L21: Most agent frameworks run one assistant or one workflow inside one process. HyperAgency runs agents the way an oper
> L27: - **Batteries included.** 25+ agent archetypes, 20+ model providers, 15+ messengers plus email, phone, webhooks, MC

## 星数曲线

```mermaid
xychart-beta
    title "vuics/h9y 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-16", "2026-12-07"]
    y-axis "stars" 35 --> 39
    line [37, 36, 37, 38, 38]
```

2026-11-07 37 → 2026-12-07 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c8a6b2225593` · [字段定义](../../DATASET.md)*
