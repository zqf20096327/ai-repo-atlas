# blixtrade/pump-fun-mcp

⭐ 31 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/blixtrade/pump-fun-mcp) · [官网](https://blixtrade.github.io/pump-fun-mcp/) · 组织维护

**给 AI 助手提供 Solana memecoin 链上研究的 MCP 服务器**

以 MCP over stdio 实现的服务器，向 Claude、Cursor 等 AI 助手提供六个只读研究工具：token 信息、rug 风险评分、持有人排行、代币筛选、鲸鱼大额交易与钱包交易记录。零依赖、无需 API key，支持三个 MCP 协议版本，错误以可读结果返回，自动等待公共 RPC 限流。只能读取链上数据，不能交易或操作钱包，数据来自免费第三方 API。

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

- 六个只读 Solana memecoin 研究工具（token 信息/rug 评分/持有人/筛选/鲸鱼与钱包交易）
- 零依赖、无需 API key，通过 npx 一行接入
- 支持 MCP 协议 2024-11-05、2025-03-26、2025-06-18
- 自动等待限流，工具错误以 isError 结果返回供助手解释

## 适用场景

- 在 Claude 中询问某 pump.fun 代币是否为 rug pull
- 用自然语言查询鲸鱼买卖流向与持有人分布
- 筛选新上线且流动性达标的新代币

## 场景标签

 · 领域:区块链/加密货币数据工具

## 证据(README 行号)

> L20: An MCP server that gives Claude, Cursor and other AI assistants six Solana memecoin research tools: token info, rug
> L93: - Speaks MCP over stdio (newline-delimited JSON-RPC 2.0) with no SDK and no dependencies. Supports protocol version

## 星数曲线

```mermaid
xychart-beta
    title "blixtrade/pump-fun-mcp 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 1 --> 33
    line [3, 4, 3, 5, 6, 7, 11, 17, 28, 31, 31]
```

2026-12-17 3 → 2027-01-02 31（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `91a0f9dbdf39` · [字段定义](../../DATASET.md)*
