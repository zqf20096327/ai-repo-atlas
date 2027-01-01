# ariadng/metatrader-mcp-server

⭐ 903 · Python · MIT · 推送 2026-03-28 · [GitHub](https://github.com/ariadng/metatrader-mcp-server) · 个人维护

**连接 AI 助手与 MetaTrader 5 的 MCP 服务器：自然语言交易**

在 AI 助手（Claude Desktop、ChatGPT via Open WebUI 等）与 MetaTrader 5 交易平台之间提供 MCP/REST/WebSocket 三类接口：AI 通过 32 个交易工具读取账户与行情数据、执行市价/挂单、修改与平仓操作。附带 Claude 可用的 Trading Terminal Assistant 技能，以及流式推送实时 tick 的 WebSocket Quote Server。要求 Python 3.10+ 与本机 MT5 终端，凭据保留在本地；MCP 协议本身不含认证，暴露 SSE 端口需自行防护。用户为交易者、量化开发者和分析师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 个交易工具：账户查询、行情/K线、下单/挂单、持仓与挂单管理
- MCP（STDIO/SSE）、REST API、WebSocket 三种接口形态
- WebSocket Quote Server 流式推送实时 tick（bid/ask/spread/volume）
- 内置 Claude Code/Claude Desktop 可安装的 Trading Terminal Assistant 技能

## 适用场景

- 在 Claude Desktop 对话中直接查询账户余额、行情并下单
- 构建量化交易机器人或行情监控面板，通过 REST/WebSocket 获取数据
- 在 Windows VPS 上远程运行 MCP 服务器供本地客户端连接

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L17: **MetaTrader MCP Server** is a bridge that connects AI assistants (like Claude, ChatGPT) to the MetaTrader 5 tradin
> L28: You → AI Assistant → MCP Server → MetaTrader 5 → Your Trades
> L34: - **🤖 Multi-AI Support** - Works with Claude Desktop, ChatGPT (via Open WebUI), and more

## 星数曲线

```mermaid
xychart-beta
    title "ariadng/metatrader-mcp-server 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 858 --> 907
    line [862, 864, 865, 866, 870, 872, 874, 877, 878, 879, 882, 884, 886, 891, 895, 896, 894, 897, 900, 901, 903]
```

2026-12-03 862 → 2027-01-01 903（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 high · 依据 README sha `7fbedf81af30` · [字段定义](../../DATASET.md)*
