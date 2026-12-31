# bitget-wallet-ai-lab/bitget-wallet-skill

⭐ 269 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/bitget-wallet-ai-lab/bitget-wallet-skill) · [官网](https://web3.bitget.com) · 组织维护 · 中文 README

**面向 AI agent 的 Bitget Wallet 技能：链上查询与兑换**

封装 Bitget Wallet API 的 AI agent skill：提供 token 发现与安全审计、余额与 K 线查询、同链/跨链 swap、代币转账、gasless 交易（EIP-7702）及 x402 支付等原子工具，覆盖多条 EVM 链与 Solana。设计上默认 human-in-the-loop：生成交易数据但不自主签名，资金操作需用户确认。零外部依赖（仅 requests/eth_account），Python 3.9+ 即可运行，可作为 Dify/LangChain 工具节点或 MCP Server 接入。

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

- 同链/跨链一步 swap，支持零原生代币的 gasless 交易（EIP-7702）
- token 安全审计、smart money/KOL 分析等链上数据工具
- 资金操作默认 human-in-the-loop，agent 不自主签名
- x402 标准 HTTP 原生支付（USDC 签名授权）

## 适用场景

- 让 AI agent 检查 meme 币安全性并获取价格报价
- 跨链/多链资产组合的批量余额与净值查询
- 在 Dify 工作流或 LangChain agent 中作为链上工具节点
- 扫描新池与异常行情并推送安全告警

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: An AI Agent skill that wraps the Bitget Wallet API, enabling natural-language-driven on-chain data queries and swap 
> L18: |**Human-in-the-Loop by Default**|Swap operations generate transaction data but never sign autonomously. User confi
> L160: AI Agent (OpenClaw / Dify / Custom)

## 星数曲线

```mermaid
xychart-beta
    title "bitget-wallet-ai-lab/bitget-wallet-skill 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-31"]
    y-axis "stars" 262 --> 270
    line [263, 264, 263, 264, 265, 264, 265, 266, 267, 269]
```

2026-12-01 263 → 2026-12-31 269（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `18aff06fde86` · [字段定义](../../DATASET.md)*
