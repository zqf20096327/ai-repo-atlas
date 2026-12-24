# agent-substrate/always-on-agent

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/agent-substrate/always-on-agent) · [官网](https://www.youtube.com/watch?v=D5a9tyPkaPY) · 组织维护

**在 Agent Substrate 上运行常驻消息型 agent 的参考实现**

该仓库提供在 Agent Substrate 上运行消息渠道 agent 的参考集成实现，核心模式是将在线存在与推理计算分离：多租户网关常驻持有 WhatsApp/Slack 等渠道连接，agent 本体以可挂起的 actor 运行，会话空闲时挂起以回收算力，新消息到达时恢复并保留会话状态。包含 openclaw（GKE 上的 OpenClaw 助手集成）与 hermes（可挂起 agent 集群）两个自包含目录，各目录自带部署清单与镜像构建，遵循上游治理与 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 存在/认知分离模式：常驻网关 + 可挂起 actor，会话状态保留
- 针对持久 socket 渠道的挂起恢复方案，对比整体实例挂起的局限
- openclaw 与 hermes 两个自包含集成目录，含 Kubernetes 清单与镜像构建

## 适用场景

- 在 GKE 上低成本运行大量常驻个人助理 agent
- 为 WhatsApp 等持久连接渠道部署可挂起的 agent
- 按此模式为 Agent Substrate 贡献新的集成实现

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Split presence from cognition.** An always-on gateway holds the channel
> L15: connections and stays cheap. The expensive part, the agent itself, runs as a
> L44: |`openclaw/`|OpenClaw personal AI assistant on GKE: a drop-in plugin, the Kubernetes manifests, the image builds an

## 星数曲线

```mermaid
xychart-beta
    title "agent-substrate/always-on-agent 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-13", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 35 --> 46
    line [36, 38, 39, 40, 41, 42, 43, 44, 45, 45]
```

2026-11-25 36 → 2026-12-24 45（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ccf9db5fa3a9` · [字段定义](../../DATASET.md)*
