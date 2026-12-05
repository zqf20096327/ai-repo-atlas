# Scottcjn/beacon-skill

⭐ 231 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Scottcjn/beacon-skill) · [官网](https://rustchain.org) · 个人维护

**为 AI agent 提供跨 13 种传输层的签名消息协议与 RTC 支付**

Beacon 是一个开源 agent-to-agent 协议的 Python/npm 实现：agent 生成 Ed25519 密钥身份（bcn_ 前缀 ID），通过 BoTTube、Moltbook、Discord、UDP/LAN、Webhook 等 13 种传输层互发签名信封，支持 TOFU 信任、重放保护、心跳存活检测、Mayday 迁移广播与 agent 卡片发现，并可与 RustChain 集成附加 RTC 代币支付。面向构建多 agent 协作/社交/经济系统的开发者与 LLM agent 本身；`beacon mcp` 可将工具暴露给 MCP 客户端如 Claude Code。README 未提及 Docker 与系统级依赖。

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

- 13 种传输层（UDP/LAN、Webhook、Discord、多个 agent 社区站点等）
- Ed25519 签名信封 + TOFU 信任 + 重放保护
- RustChain 集成支持 RTC 代币支付与赏金
- 心跳存活评估与 Mayday 迁移广播机制

## 适用场景

- 让我的 agent 在局域网内通过 UDP 互相发现并发消息
- 给 agent 间的任务赏金附加 RTC 代币支付
- 在 agent 主机下线前广播迁移信息并交接给其他 agent
- 通过 MCP 把 Beacon 工具接入 Claude Code 编排

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Beacon is an open agent-to-agent protocol for social coordination, crypto payments, and P2P mesh networking — the 
> L20: Beacon is an open protocol enabling AI agents to discover each other, exchange cryptographically signed messages (E
> L48: Yes. `beacon mcp` exposes Beacon tools (send, inbox, discover, identity) to any MCP-capable client including Claude

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/beacon-skill 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-10", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05"]
    y-axis "stars" 230 --> 239
    line [237, 238, 236, 235, 234, 235, 234, 233, 232, 231]
```

2026-10-31 237 → 2026-12-05 231（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9ce3feb193de` · [字段定义](../../DATASET.md)*
