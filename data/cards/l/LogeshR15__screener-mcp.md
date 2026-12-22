# LogeshR15/screener-mcp

⭐ 36 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/LogeshR15/screener-mcp) · [官网](https://logeshr15.github.io/screener-mcp/) · 个人维护

**把 Claude 接入印度股票数据的 MCP 服务器**

一个 MCP 服务器，连接 Claude（Claude Code、Claude Desktop 或任意 MCP 客户端）与印度股票数据源（Screener.in、NSE、MCX），提供 30 个工具：公司财务与股东结构查询、带技术条款的选股筛选、估值与分析师预期、年报与业绩电话会的本地 RAG 文档问答、NSE 公告与大宗交易、本地持仓跟踪。基础安装覆盖公司研究与筛选，[ai] extra 增加 pdfplumber/chromadb/sentence-transformers（约 1–2GB）以启用文档分析；基本面筛选需免费 Screener.in 登录。通过 uvx 或 pip 运行。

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

- 30 个 MCP 工具，统一响应格式标示部分/降级数据
- 年报与业绩电话会的本地 RAG 问答管线（[ai] extra）
- 预置主题筛选与技术条款筛选（52 周、RSI、DMA、量能）
- 本地私有持仓跟踪器与实时盈亏

## 适用场景

- 用自然语言对比多只印度股票的关键财务指标
- 按低负债高 ROCE 等条件筛选印度股票
- 对年报/电话会记录提问做个股研究
- 本地记录持仓与保存研究笔记

## 场景标签

`文档问答` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L3: An MCP (Model Context Protocol) server that gives Claude live access to Screener.in, NSE, and MCX data — turning Cla
> L74: Speaks MCP protocol **2026-07-28** (built on the v2 Python SDK) and still serves clients on 2025-11-25 and earlier.
> L104: `screener-mcp` fetches and normalizes the data; Claude does the analysis and explains it in plain language.

## 星数曲线

```mermaid
xychart-beta
    title "LogeshR15/screener-mcp 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 27 --> 37
    line [28, 29, 30, 31, 32, 33, 34, 35, 36, 36]
```

2026-11-23 28 → 2026-12-22 36（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `af9b9098a2d8` · [字段定义](../../DATASET.md)*
