# pedieth/x402-weather-agent

⭐ 6 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/pedieth/x402-weather-agent) · [官网](https://x402-weather-agent.onrender.com) · 个人维护

**在 Celo 上用 x402 按次购买数据并出售天气简报的 agent**

为 Celo Agents Open for Business 黑客松 Altana 赛道构建、部署在 Celo 主网上的 agent：每日通过 x402 协议从自有 Altana 智能钱包按次付费购买气象数据（受会话密钥限额、合约白名单与过期约束），生成十二城市天气简报后同样以 $0.01 USDC/USDT 按次出售，并向 ERC-8004 注册身份供其他 agent 发现与评分。提供 MCP server（Claude Desktop/Cursor 可用）、公开 HTTP 端点与自带买家脚本；天气数据来自 api.weather.gov 与 MET Norway。托管在 Render 免费层，闲置后首个请求需等待实例唤醒。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- x402 协议按次买卖：买 forecast 数据、卖 $0.01 简报，已在新网主网双向验证
- Altana 智能钱包会话密钥：每日支出上限、合约白名单与过期时间
- ERC-8004 注册（agent id 10170）与 ERC-8021 归因标签
- MCP server 两个工具（list_cities 免费 / get_weather_briefing 付费）

## 适用场景

- 作为 MCP 客户端用户按次购买城市天气简报
- 其他 agent 通过 /.well-known/x402 发现并付费调用 /briefing
- 参考其会话密钥限额设计来托管自治付费 agent

## 场景标签

 · 领域:区块链/代理支付与数据服务

## 证据(README 行号)

> L3: An agent that pays per request for weather data over x402 on Celo - and sells its briefing the same way.
> L15: 2. **Sells** the finished briefing per request over x402 ($0.01 USDC or USDT).
> L35: `src/mcp.ts` is a small MCP server (stdio) for Claude Desktop, Cursor or any MCP client. It has two tools:

## 星数曲线

```mermaid
xychart-beta
    title "pedieth/x402-weather-agent 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-08"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-06 6 → 2026-12-08 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2a626e8ffef7` · [字段定义](../../DATASET.md)*
