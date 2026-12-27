# blixtrade/pump-fun-mcp

⭐ 17 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/blixtrade/pump-fun-mcp) · [官网](https://blixtrade.github.io/pump-fun-mcp/) · 组织维护

**给 Claude/Cursor 等 AI 助手提供 Solana memecoin 链上研究工具的 MCP server**

以 MCP（stdio 上的 JSON-RPC 2.0）暴露六个 Solana/pump.fun 研究工具：代币信息、rug 风险评分、头部持有人、代币筛选、大额交易与钱包交易记录，全部只读、零依赖、无需 API key。面向使用 Claude Code、Claude Desktop、Cursor、Windsurf 等客户端的用户。限制：不能交易或触碰钱包；公共 RPC 下 wallet_trades 读取速度约每秒一笔，可通过设置 SOLANA_RPC_URL 提升。维护方 Blix Trade 另提供含交易功能的 BLIX 终端。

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

- 六个只读工具：token_info、rug_check、top_holders、screen_tokens、whale_trades、wallet_trades
- MCP over stdio，无 SDK、零依赖、无需 API key
- 支持 MCP 协议版本 2024-11-05、2025-03-26、2025-06-18
- 工具错误以 isError 结果返回，便于助手向用户解释

## 适用场景

- 在 Claude 里询问某个 pump.fun 代币是否有 rug 风险
- 筛选高流动性的新发行 memecoin
- 追踪某钱包的 memecoin 买卖记录或今日大额卖家

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: An MCP server that gives Claude, Cursor and other AI assistants six Solana memecoin research tools: token info, rug 
> L68: - Speaks MCP over stdio (newline-delimited JSON-RPC 2.0) with no SDK and no dependencies. Supports protocol version

## 星数曲线

```mermaid
xychart-beta
    title "blixtrade/pump-fun-mcp 星数(近 8 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 18
    line [3, 4, 3, 5, 6, 7, 11, 17]
```

2026-12-17 3 → 2026-12-27 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `3d70fa367281` · [字段定义](../../DATASET.md)*
