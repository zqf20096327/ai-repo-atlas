# gebruder/wirken

⭐ 225 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/gebruder/wirken) · [官网](https://wirken.ai) · 个人维护

**面向企业的自主 agent 安全网关：隔离、审计与凭据管控**

以单个静态 Rust 二进制分发的企业级 agent 网关：作为团队消息渠道（Telegram/Discord/Slack/Teams/Matrix 等）与 AI agent 之间的交换机，也以代理模式为不自带的 coding agent 转发模型调用与 MCP 工具调用。核心机制：加密凭据库使密钥不接触模型、三级权限与逐次审批、默认无网络的容器沙箱执行 shell、哈希链审计日志、按 agent 的预算上限。面向需要为 agent 行为负责的安全团队。模型连接不绑定特定供应商，本地权重经 Ollama 等后端可互换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 凭据留在加密 vault，agent 与 LLM 均不可见
- 哈希链审计日志，支持签名锚点离机校验
- shell 默认在无网络的一次性容器沙箱执行
- 代理模式记录外部客户端的模型调用与 MCP 工具调用

## 适用场景

- 安全团队为接入消息渠道的 AI agent 建立统一管控与审计
- 让 coding agent 通过代理模式调用模型与工具而不持有原始密钥
- 在隔离网络/气隙环境内部署受控 agent

## 场景标签

`网络安全` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L7: Wirken is the enterprise gateway for autonomous agents: the switchboard
> L59: - **Clients Wirken does not run get the same record and the same gate.** In

## 星数曲线

```mermaid
xychart-beta
    title "gebruder/wirken 星数(近 13 点)"
    x-axis ["2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 214 --> 226
    line [215, 217, 218, 219, 220, 221, 222, 223, 222, 223, 224, 225, 225]
```

2026-11-16 215 → 2026-12-15 225（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `48baaaa35a5b` · [字段定义](../../DATASET.md)*
