# blixtrade/pump-fun-mcp

⭐ 31 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/blixtrade/pump-fun-mcp) · [官网](https://blixtrade.github.io/pump-fun-mcp/) · 组织维护

**为 AI 助手提供 Solana memecoin/pump.fun 研究工具的 MCP server**

以 MCP over stdio 运行的 server，向 Claude、Cursor 等 AI 助手提供六个只读研究工具：代币信息、rug 检查（0-100 风险分）、top holders、代币筛选、巨鲸交易与钱包交易记录。零依赖、无需 API key，支持三个 MCP 协议版本，通过免费第三方 API 获取链上数据并内置限速等待。限制为只读、不能交易或操作钱包，钱包交易读取速度受公共 RPC 限制。提供 npm 包、Claude Code 接入方式、git clone 源码运行和编程式调用接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个只读 Solana memecoin 研究工具（token_info/rug_check/top_holders/screen_tokens/whale_trades/wallet_trades）
- MCP over stdio，零依赖、无 SDK、无 API key
- 工具错误以 isError 结果返回，便于助手解释而非失败
- 支持 MCP 协议版本 2024-11-05、2025-03-26、2025-06-18

## 适用场景

- 在 Claude Code/Claude Desktop 中询问某代币是否有 rug 风险
- 筛选 pump.fun 上流动性超过一定金额的新币
- 查看某钱包最近的 memecoin 买卖记录或巨鲸净流向

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L19: An MCP server that gives Claude, Cursor and other AI assistants six Solana memecoin research tools: token info, rug
> L38: You need Node.js 22 or newer. There is nothing else to install: no dependencies, no API keys.
> L90: - Speaks MCP over stdio (newline-delimited JSON-RPC 2.0) with no SDK and no dependencies. Supports protocol version

## 星数曲线

```mermaid
xychart-beta
    title "blixtrade/pump-fun-mcp 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1 --> 33
    line [3, 4, 3, 5, 6, 7, 11, 17, 28, 31, 31]
```

2026-12-17 3 → 2026-12-31 31（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `13d704f01918` · [字段定义](../../DATASET.md)*
