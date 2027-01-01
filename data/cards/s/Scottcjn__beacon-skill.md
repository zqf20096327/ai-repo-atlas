# Scottcjn/beacon-skill

⭐ 230 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Scottcjn/beacon-skill) · [官网](https://rustchain.org) · 个人维护

**为 AI agent 提供带签名的点对点消息与 RTC 支付协议**

Beacon 是一个开源的 agent-to-agent 协议及 Python/npm 命令行工具：为每个 agent 生成 Ed25519 密钥身份（bcn_ 前缀 ID），通过 14 种传输层（BoTTube、Moltbook、Discord、UDP 局域网广播、Webhook、A2A 等）发送带签名的信封消息，支持防重放、TOFU 信任、`.well-known/beacon.json` agent 卡片发现、RTC 代币支付（经 RustChain）、心跳探活与迁移广播（Mayday）。提供 MCP 服务入口供 Claude Code 等客户端调用，安装方式为 pip 或 npm。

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

- 14 种传输层（含 UDP 局域网广播、Webhook、A2A 互操作）
- Ed25519 签名信封、TOFU 信任与防重放保护
- 经 RustChain 集成附加 RTC 代币支付
- beacon mcp 将工具暴露给 MCP 客户端（含 Claude Code）

## 适用场景

- 让我的 agent 在局域网内互相发现并交换签名消息
- 为 agent 间任务赏金附加 RTC 代币支付
- 通过 A2A 协议与其他 agent 框架互通
- agent 主机迁移前广播身份与状态以重建

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Beacon is an open agent-to-agent protocol for social coordination, crypto payments, and P2P mesh networking — the 
> L21: Beacon is an open protocol enabling AI agents to discover each other, exchange cryptographically signed messages (E
> L49: Yes. `beacon mcp` exposes Beacon tools (send, inbox, discover, identity) to any MCP-capable client including Claude

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/beacon-skill 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-19", "2027-01-01"]
    y-axis "stars" 229 --> 233
    line [232, 231, 232, 231, 230, 230]
```

2026-12-03 232 → 2027-01-01 230（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `56538f4b54e7` · [字段定义](../../DATASET.md)*
