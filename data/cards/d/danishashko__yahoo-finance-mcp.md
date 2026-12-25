# danishashko/yahoo-finance-mcp

⭐ 29 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/danishashko/yahoo-finance-mcp) · [官网](https://www.npmjs.com/package/yahoo-finance-mcp-server) · 个人维护

**给 Claude 等 MCP 客户端提供 Yahoo Finance 免费金融数据的服务器**

以 MCP 协议运行的本地服务器，通过 npx 一条命令启动，暴露 18 个只读工具：实时报价、历史 OHLCV、财务报表、分析师评级与预测、期权链、机构与内部人持仓、股票筛选器、ETF/基金持仓、行业概览和市场新闻。数据来自 Yahoo Finance 公开接口（yfinance 库），无需 API key。工具默认返回 markdown，可请求 JSON 与结构化内容；支持 stdio 与 Streamable HTTP 两种传输方式。所有工具只读，不提供交易功能。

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

- 18 个只读金融数据工具覆盖报价、财报、期权、持仓与筛选器
- 无需 API key，读取 Yahoo Finance 公开数据
- 支持 stdio 与 Streamable HTTP 传输，兼容任意 MCP 客户端
- 每个结果附带符合 outputSchema 的结构化内容

## 适用场景

- 在 Claude Desktop 里直接用自然语言查询股票行情与财报
- 给 Cursor/Windsurf 等 AI 编码工具接入金融数据工具
- 通过 HTTP 模式让 n8n 等只接受 URL 的工作流客户端调用行情数据
- 查询财报日历、分析师评级与内部人交易等研究信息

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L8: Free Yahoo Finance MCP server with no API key. 18 read-only tools give Claude, Claude Code, Cursor, VS Code, Windsur
> L240: This server never talks to a model. Your client starts it as a local process and

## 星数曲线

```mermaid
xychart-beta
    title "danishashko/yahoo-finance-mcp 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-24", "2026-12-25"]
    y-axis "stars" 26 --> 30
    line [27, 28, 29, 29]
```

2026-11-26 27 → 2026-12-25 29（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `22a862052511` · [字段定义](../../DATASET.md)*
