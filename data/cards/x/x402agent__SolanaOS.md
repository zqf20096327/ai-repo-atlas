# x402agent/SolanaOS

⭐ 12 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/x402agent/SolanaOS) · [官网](https://solanaos.net) · 组织维护

**面向交易者/运营者/开发者的 Solana 本地自治代理运行时**

以 Go 运行时为核心的 Solana 本地优先运行栈：包含 OODA 交易循环（现货/兑换/永续）、带本地金库学习与 Honcho 会话记忆的记忆栈、跨 Telegram/Chrome/macOS/Android/web 的控制面、面向技能与远程代理控制的 HTTP+SSE 网关，以及两个 MCP server（供 Claude Desktop/Cursor 接入）。安装提供源码 start.sh、Make、Docker Compose 与 Fly.io 部署脚本。仓库同时进行 Lean 4 重写，含控制 API 与风险门限的 Go↔Rust↔Lean 一致性检查；README 声明本地检查不构成完整运行时认证或链上部署证据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OODA 交易循环覆盖现货、兑换与永续（SolanaTracker/Jupiter/Hyperliquid/Aster）
- 两个 MCP server 接入 Claude Desktop / Cursor（:3001/:3000）
- Go 运行时之外提供 Lean 4 控制服务与风险门限一致性验证
- 多控制面：Telegram、Chrome 扩展、macOS、Android、web，另有 Arduino Modulino 可选硬件层

## 适用场景

- 本地运行自治 Solana 交易与研究代理
- 给代理配置独立钱包并经 MCP 从 Claude Desktop/Cursor 控制
- 在 Fly.io 上一键部署网关与守护进程
- 将可复用代理技能发布到公开 Hub 注册表

## 场景标签

`金融量化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: Autonomous local-first runtime for Solana trading, research, wallets, automation, agent memory, Seeker/mobile contr
> L213: - an OODA trading loop for spot, swaps, and perp workflows
> L156: |`solanaos gateway`|`:8080`|HTTP + SSE gateway — all tools over REST|

## 星数曲线

```mermaid
xychart-beta
    title "x402agent/SolanaOS 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-26", "2026-12-31"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-01 11 → 2026-12-31 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `24c7138a6237` · [字段定义](../../DATASET.md)*
