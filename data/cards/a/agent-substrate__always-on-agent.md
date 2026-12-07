# agent-substrate/always-on-agent

⭐ 41 · Python · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/agent-substrate/always-on-agent) · [官网](https://www.youtube.com/watch?v=D5a9tyPkaPY) · 组织维护

**在 Agent Substrate 上运行常驻消息代理的参考集成**

本仓库是运行常驻（always-on）消息代理的参考集成集合，每个集成一个自包含目录。核心模式是将在线呈现与认知计算分离：一个多租户网关持有 WhatsApp/Slack 等渠道连接并保持常驻，代理本体作为可挂起的 Substrate actor 运行，会话空闲时被挂起以回收计算资源，新消息到达时恢复并保留会话状态。含 openclaw（GKE 上的个人 AI 助手）与 hermes（可挂起代理集群）两个集成及共享架构文档，各集成目录内含构建与部署所需全部内容。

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

- 在线呈现与认知分离：网关常驻、代理 actor 可挂起恢复
- 恢复时保留完整会话状态
- 自包含集成目录：openclaw/ 与 hermes/，含 K8s 清单与镜像构建
- Apache 2.0 许可，遵循项目治理规范

## 适用场景

- 在 GKE 上部署常驻 WhatsApp/Slack 个人助理代理
- 降低大量空闲代理实例的常驻运行成本
- 为基于持久 socket 的渠道设计代理挂起/恢复方案

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Reference integrations that run a real agent on Agent Substrate,
> L14: **Split presence from cognition.** An always-on gateway holds the channel
> L44: |`openclaw/`|OpenClaw personal AI assistant on GKE: a drop-in plugin, the Kubernetes manifests, the image builds an

## 星数曲线

```mermaid
xychart-beta
    title "agent-substrate/always-on-agent 星数(近 13 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-07"]
    y-axis "stars" 24 --> 42
    line [25, 28, 30, 32, 33, 34, 35, 36, 38, 39, 40, 41, 41]
```

2026-11-07 25 → 2026-12-07 41（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `353fd2af1e69` · [字段定义](../../DATASET.md)*
