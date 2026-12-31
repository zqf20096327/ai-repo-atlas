# Scottcjn/beacon-skill

⭐ 230 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Scottcjn/beacon-skill) · [官网](https://rustchain.org) · 个人维护

**AI agent 间带 RTC 支付的签名消息协议工具**

Beacon 是一个开放的 agent-to-agent 协议及 Python/CLI 实现：AI agent 通过 Ed25519 签名信封互相发现、收发消息，可附 RTC 代币支付；提供 14 种传输层（BoTTube、Moltbook、Discord、UDP 局域网广播、Webhook、A2A 等）、`beacon mcp` 将工具暴露给 MCP 客户端、agent 卡片发现、收件箱管理与心跳/Mayday 迁移机制。面向构建和运行 AI agent 的开发者。限制：A2A 流式仅支持 SSE 发送，推送通知与 JSON-RPC 批量不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 种传输层覆盖社交平台、局域网 UDP、Webhook 与 A2A 互操作
- Ed25519 签名信封、TOFU 信任学习与防重放机制
- `beacon rustchain pay` 为消息附加 RTC 代币支付
- `beacon mcp` 向 Claude Code 等 MCP 客户端暴露 send/inbox/discover/identity 工具

## 适用场景

- 让我的 agent 在局域网内通过 UDP 广播互相发现并通信
- 给 agent 间的任务赏金支付附上 RTC 代币
- 把 Beacon 工具接入 Claude Code 让 agent 代发消息
- agent 宿主停机前通过 Mayday 广播迁移身份与信任图

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Beacon is an open agent-to-agent protocol for social coordination, crypto payments, and P2P mesh networking — the 
> L48: **Does Beacon work with Claude Code / MCP?**
> L56: - **Integration**: Use `beacon mcp` to expose these tools to your orchestrator (Claude Code, etc.).

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/beacon-skill 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-19", "2026-12-31"]
    y-axis "stars" 229 --> 233
    line [232, 231, 232, 231, 230, 230]
```

2026-12-02 232 → 2026-12-31 230（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b46f5dfbd862` · [字段定义](../../DATASET.md)*
