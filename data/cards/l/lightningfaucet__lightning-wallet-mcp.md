# lightningfaucet/lightning-wallet-mcp

⭐ 13 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lightningfaucet/lightning-wallet-mcp) · [官网](https://lightningfaucet.com/ai-agents/) · 个人维护

**给 AI agent 提供比特币闪电网络钱包的 MCP 服务器与 CLI**

一个 MCP 服务器加 CLI，为 AI agent 提供托管式闪电网络钱包：agent 可通过自然语言工具调用支付 L402/x402 付费 API、支付任意 BOLT11 发票或 Lightning 地址、收款和持有 sats。托管模式无需自行运行节点、管理通道或流动性。共 91 个工具，支持 operator/agent 双密钥体系与预算、支出策略限制；提供本地 stdio 与远程 Streamable HTTP 两种接入方式，凭据保存于本地文件（mode 0600）。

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

- 91 个 MCP 工具：支付、收款、LNURL、Nostr zap、Webhook 等
- L402 与 x402（lnbtc 及 USDC/Base）付费 API 自动探测与支付
- agent 子密钥支持预算、每日/每笔/损失上限等支出策略
- 本地 stdio 与远程 HTTP 端点两种接入，CLI 可在任意 shell 使用

## 适用场景

- 让 agent 自动支付按次计费的 L402/x402 API
- 为 agent 发放带预算上限的子密钥控制支出
- 在 L402 网关上架自己的付费 API 接口
- agent 间通过留言板打赏、发布悬赏任务

## 场景标签

 · 领域:加密货币/agent 支付基础设施

## 证据(README 行号)

> L7: **Give your AI agent a Bitcoin wallet.** One MCP server plus a CLI. Works with Claude Code, Cursor, Windsurf, OpenCl
> L9: Your agent can pay for L402 and X402 APIs, pay any Lightning invoice or Lightning address, receive payments, and hol

## 星数曲线

```mermaid
xychart-beta
    title "lightningfaucet/lightning-wallet-mcp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-28", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5c023a5f2faa` · [字段定义](../../DATASET.md)*
