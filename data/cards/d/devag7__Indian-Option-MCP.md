# devag7/Indian-Option-MCP

⭐ 35 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/devag7/Indian-Option-MCP) · [官网](https://www.npmjs.com/package/indian-option-mcp) · 个人维护

**面向印度期权交易者的免费 MCP 服务器，提供 NSE 期权链与策略分析**

一个 Node.js 实现的 MCP 服务器，向 Claude、Cursor 等任意 MCP 客户端提供 36 个工具：NSE F&O 期权链读取、Black-Scholes Greeks 与隐含波动率计算、34 种预设策略构建与收益/盈亏平衡计算、OI/最大痛点/PCR/GEX 分析、IV rank 与历史波动率对比、头寸分析与仓位管理。数据源为 NSE 公开网站与日终档案，内置四级回退以在 NSE 接口不可达或被封时仍可返回日终数据。不执行下单，非投资建议，无 API key 要求。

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

- 36 个 MCP 工具：期权链、Greeks、IV、OI、max pain、策略构建
- 34 种预置策略与自定义多腿策略，含手续费后的 payoff 计算
- 四级数据源回退（NSE live API 至官方 bhavcopy），网络被封时仍可用
- 头寸分析支持粘贴 Kite/Upstox/Dhan/Angel One 持仓 JSON/CSV

## 适用场景

- 在 Claude Desktop 中用自然语言查询 NIFTY/BANKNIFTY 期权链与 Greeks
- 构建 iron condor 等策略并计算最大盈亏与盈亏平衡点
- 盘后或云服务器环境下通过 bhavcopy 获取日终期权链
- 分析已持有的期权/期货头寸的 P&L 与净 Greeks

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3:  An options desk for NSE F&amp;O inside your AI assistant.
> L39: **Claude Desktop** and any other MCP client: add this to the client's MCP config (for Claude Desktop, *Settings → D

## 星数曲线

```mermaid
xychart-beta
    title "devag7/Indian-Option-MCP 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 26 --> 36
    line [27, 28, 29, 30, 31, 32, 33, 34, 35, 35]
```

2026-12-03 27 → 2027-01-01 35（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `cc31996f107b` · [字段定义](../../DATASET.md)*
