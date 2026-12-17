# devag7/Indian-Option-MCP

⭐ 30 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/devag7/Indian-Option-MCP) · [官网](https://www.npmjs.com/package/indian-option-mcp) · 个人维护

**为交易者提供接入 AI 助手的 NSE 期权数据与分析 MCP 服务器**

面向印度 NSE F&O 交易者的 MCP 服务器，提供 33 个工具：实时期权链、Black-Scholes Greeks 与 IV 计算、34 种预置策略构建、OI/max pain/PCR 分析、IV rank 与 HV 对比、FII/DII 持仓、风险管理与扫描器。数据源四层自动回退（NSE v3→旧版 API→实时衍生品流→官方 bhavcopy），在市场收盘后或 NSE 屏蔽的网络仍可提供数据。面向在 Claude、Cursor 等 MCP 客户端中以自然语言操作期权分析的用户。MIT 许可，Node.js 20+ 运行，无 API key 要求；可选接入 Zerodha Kite。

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

- 33 个 MCP 工具：期权链、Greeks、IV 分析、策略构建、风险管理
- 四层数据源自动回退，NSE 屏蔽网络或盘后仍可工作
- 34 种预置策略（牛市/熊市/中性/波动率）与自定义多腿策略
- 无需 API key 与账户，Node.js 20+ 即可运行

## 适用场景

- 在 Claude/Cursor 中用自然语言查询 NIFTY 期权链与 Greeks
- 构建 iron condor 等策略并计算损益、盈亏平衡与保证金
- 分析 OI 支撑阻力、max pain 与 IV/HV 估值状态
- 跟踪已有持仓的实时 P&L 与净 Greeks

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  An options desk for NSE F&amp;O inside your AI assistant.
> L23: claude mcp add indian-options -- npx -y indian-option-mcp
> L33: **Claude Desktop** and any other MCP client: add this to the client's MCP config (for Claude Desktop, *Settings → D

## 星数曲线

```mermaid
xychart-beta
    title "devag7/Indian-Option-MCP 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-12-03 27 → 2026-12-17 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d47c8a774747` · [字段定义](../../DATASET.md)*
