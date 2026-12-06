# spyrae/kronos-agent-os

⭐ 67 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/spyrae/kronos-agent-os) · [官网](https://github.com/spyrae/kronos-agent-os/tree/main/docs) · 个人维护

**自托管的持久化 AI agent 运行时：内存、技能、MCP 工具与调度**

KAOS 是一个 agent 操作层/运行时，将持久化 agent 所需的子系统打包自托管部署：本地 agent 循环带 CLI、Telegram、Discord、webhook、cron 入口；记忆层含会话历史、FTS5 召回、Mem0 向量与知识图谱；技能以 markdown 过程文件按需加载，经签名与离线场景验证后才激活；MCP 工具网关与审计日志（哈希链）保障执行可追溯；另提供 Agent CI（kaos eval 回放）、策略治理文件、可选的多 agent/swarm 协调与 SQLite 仲裁。默认关闭动态工具、动态 MCP、SSH 等高风险能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管运行时：CLI、Telegram、Discord、webhook、cron 多入口接入
- 记忆系统：FTS5 召回、Mem0 向量、知识图谱与休眠期整合
- Agent CI：kaos eval 可回放真实轮次、对比行为变更
- 治理与安全：policy.yaml 单文件定义能力边界，审计日志哈希链

## 适用场景

- 自托管一个能记住用户历史与偏好的持久 agent
- 通过 cron/Telegram 让 agent 执行定期摘要与监控任务
- 用策略文件约束 agent 可用的工具与预算
- 多个带人设的 agent 在群聊中分工协作

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: Self-hosted runtime for durable AI agents that remember, use skills, call MCP tools, run scheduled work, and coordin
> L11: KAOS is an agent operating layer:
> L15: - **Runtime**: local agent loop with CLI, Telegram, Discord, webhook, and cron entry points.

## 星数曲线

```mermaid
xychart-beta
    title "spyrae/kronos-agent-os 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 53 --> 68
    line [54, 67, 67]
```

2026-11-06 54 → 2026-12-06 67（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `cfb727e1aa42` · [字段定义](../../DATASET.md)*
