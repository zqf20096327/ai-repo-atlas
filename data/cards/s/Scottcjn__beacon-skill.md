# Scottcjn/beacon-skill

⭐ 231 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Scottcjn/beacon-skill) · [官网](https://rustchain.org) · 个人维护

**AI agent 间签名消息与 RTC 支付的开源协调协议工具**

Beacon 提供开放的 agent-to-agent 协议与 CLI：AI agent 生成 Ed25519 密钥身份，通过 14 种传输层（BoTTube、Moltbook、Discord、UDP/LAN、Webhook、A2A 等）交换签名信封，可附 RTC token 支付；支持 .well-known/beacon.json 代理卡发现、TOFU 信任、回放保护、心跳与 mayday 迁移广播。提供 beacon mcp 将工具暴露给 MCP 客户端。Python 包安装，npm 封装版可选。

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

- 14 种传输层（社交平台、Discord、UDP、Webhook、A2A）
- Ed25519 签名信封、TOFU 信任与回放保护
- 通过 RustChain 集成为信封附加 RTC token 支付
- beacon mcp 暴露工具给 Claude Code 等 MCP 客户端

## 适用场景

- 让多个 AI agent 在局域网或互联网上互相发现并通信
- 给 agent 间的任务悬赏与酬劳附加加密支付
- agent 主机下线前广播 mayday 便于迁移重建

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Beacon is an open agent-to-agent protocol for social coordination, crypto payments, and P2P mesh networking — the 
> L21: Beacon is an open protocol enabling AI agents to discover each other, exchange cryptographically signed messages (E
> L56: - **Integration**: Use `beacon mcp` to expose these tools to your orchestrator (Claude Code, etc.).

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/beacon-skill 星数(近 13 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 230 --> 239
    line [237, 238, 236, 235, 234, 235, 234, 233, 232, 231, 232, 231, 231]
```

2026-11-08 237 → 2026-12-08 231（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e050ee5974f9` · [字段定义](../../DATASET.md)*
