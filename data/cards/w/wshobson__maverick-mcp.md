# wshobson/maverick-mcp

⭐ 746 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/wshobson/maverick-mcp) · [官网](https://sethhobson.com) · 个人维护

**本地股票分析 MCP 服务器：为 AI 助手接 Yahoo Finance 行情与回测工具**

以 MCP 服务器形式运行的股票市场分析工具集，v1.2.2 提供 38 个核心工具、12 个可选回测工具和 3 个可选研究工具，覆盖行情与技术指标（RSI/MACD/支撑阻力）、选股筛选、持仓跟踪、自选列表与交易日志。数据来自 Yahoo Finance（yfinance），核心工具无需 API key，本地数据库存储持仓与日志。通过 STDIO 或 HTTP 连接 Claude Desktop、Codex、Cursor、VS Code 等客户端；回测与研究为可选 extra，研究功能需配置语言模型与 Exa/SearXNG。声明仅用于教育信息用途，不下单、不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 38 个核心工具：行情、技术分析、选股、持仓与交易日志
- 可选回测 extra 含网格搜索优化、walk-forward、蒙特卡洛模拟与随机森林 ML 预测器
- 核心工具无需 API key，数据与记录存本地（SQLite 默认）
- 支持 STDIO 与 Streamable HTTP 两种连接方式，提供 Docker 镜像

## 适用场景

- 让 Claude Desktop 等客户端直接查询股票行情与技术指标
- 在本地记录并跟踪持仓、自选列表和交易日志
- 对历史数据运行策略回测与参数优化
- 带引用来源的公司与行业研究（需配置模型与搜索）

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: MaverickMCP is an open-source stock market MCP server for stock analysis,
> L13: MCP means Model Context Protocol, the standard that lets an AI assistant call
> L14: external tools. Use MaverickMCP with clients such as Claude Desktop, Codex,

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `315aa0475edc` · [字段定义](../../DATASET.md)*
