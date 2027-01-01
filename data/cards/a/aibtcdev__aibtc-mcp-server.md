# aibtcdev/aibtc-mcp-server

⭐ 13 · TypeScript · 推送 2026-12-31 · [GitHub](https://github.com/aibtcdev/aibtc-mcp-server) · 组织维护

**为 AI agent 提供 Bitcoin/Stacks 钱包与 DeFi 操作的 MCP 服务器**

以 stdio MCP 服务器形式运行，为 AI agent 提供 290+ 工具：Bitcoin L1 余额与转账、Stacks 交易、sBTC、SIP-010 代币、SIP-009 NFT、ALEX/Zest DeFi、PoX 质押、BNS 域名与 x402 支付。agent 拥有独立钱包，凭据以 AES-256-GCM 加密存本地。提供 npx 安装器为 Claude Code/Desktop、Cursor 等客户端写入配置，内置 OpenRouter bridge 驱动工具调用循环，支持 --read-only、spend 上限等安全旗标与工具分组按需加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 290+ 工具覆盖 Bitcoin L1 与 Stacks L2 操作
- agent 独立钱包，AES-256-GCM 加密存储、自动锁定
- 内置 OpenRouter bridge 及 --read-only/--allow/--block/--max-spend 安全旗标
- 提供工具分组 profile（core 31 工具）控制上下文加载

## 适用场景

- 让 agent 帮我管理 BTC/STX 钱包并发起转账
- 通过对话查询 sBTC 余额或执行 DeFi 兑换与借贷
- 让 agent 自动调用付费 API 并以 x402 处理付款

## 场景标签

`工作流自动化` `金融量化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: Bitcoin-native MCP server for AI agents: BTC/STX wallets, DeFi yield, sBTC peg, NFTs, and x402 payments.
> L13: - **290+ Tools** - Bitcoin L1 + comprehensive Stacks L2 operations
> L52: This is a standard stdio MCP server, so it works with **any** MCP-compatible client. Claude Code is the default `--

## 星数曲线

```mermaid
xychart-beta
    title "aibtcdev/aibtc-mcp-server 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-07", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6d45f13c65a2` · [字段定义](../../DATASET.md)*
