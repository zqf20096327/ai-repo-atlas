# wshobson/maverick-mcp

⭐ 746 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wshobson/maverick-mcp) · [官网](https://sethhobson.com) · 个人维护

**让 AI 助手调用股票分析工具的本地 MCP 服务器**

基于 MCP 协议的本地股票市场服务器，通过 yfinance 提供 Yahoo Finance 行情与基本面数据，包含 38 个核心工具（行情、RSI/MACD 技术分析、选股筛选、持仓跟踪、自选列表、交易日志），另有 12 个可选回测工具与 3 个可选研究工具。核心工具无需 API key，数据与持仓记录存于本地 SQLite；支持 Claude Desktop、Codex、Cursor、VS Code 等 MCP 客户端。明确声明仅用于教育与信息用途，不下单、不构成投资建议，市场数据可能延迟或有误。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个核心工具无需 API key，本地运行
- 通过 yfinance 接入 Yahoo Finance，支持多交易所后缀
- 可选 backtesting/research 扩展包提供 Python 回测与带引用的网络研究
- 支持 STDIO 与 Streamable HTTP 两种传输方式及 Docker 部署

## 适用场景

- 让 AI 助手查询行情并计算 RSI/MACD 等技术指标
- 在本地记录持仓、自选列表和交易日志并计算盈亏
- 对历史数据运行策略回测与参数优化
- 对话式运行看多/看空/供需筛选并获取带引用的公司研究

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: MaverickMCP is an open-source stock market MCP server for stock analysis,
> L13: MCP means Model Context Protocol, the standard that lets an AI assistant call
> L246: Supported model providers are `anthropic`, `openai`, `openrouter`, and

## 星数曲线

```mermaid
xychart-beta
    title "wshobson/maverick-mcp 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 735 --> 747
    line [736, 737, 738, 737, 738, 740, 742, 744, 745, 746, 746]
```

2026-11-25 736 → 2026-12-24 746（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `14106c318bb9` · [字段定义](../../DATASET.md)*
