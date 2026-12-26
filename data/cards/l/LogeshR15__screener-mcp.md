# LogeshR15/screener-mcp

⭐ 39 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/LogeshR15/screener-mcp) · [官网](https://logeshr15.github.io/screener-mcp/) · 个人维护

**将 Claude 接入印度股票数据的 MCP 服务器，供个人研究**

screener-mcp 是一个 MCP 服务器，将 Claude（Claude Code、Claude Desktop 或任意 MCP 客户端）连接到 Screener.in、NSE、MCX 的印度股票数据，提供 30 个工具：公司财务、股票筛选、年报与电话会议记录的本地 RAG 问答、NSE 公告、大宗交易、本地持仓跟踪等。基础功能无需登录；基本面筛选需免费 Screener.in 账号。通过 uvx/PyPI 分发，[ai] extra 增加 pdfplumber、chromadb、sentence-transformers 依赖，在 Linux 上拉取 CUDA 版 torch（约 6GB）。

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

- 提供 30 个 MCP 工具，统一响应格式标注数据缺失
- 本地 RAG 管道支持对年报和电话会议记录提问
- 兼容 MCP 协议 2026-07-28，并向后兼容 2025-11-25 及更早客户端
- 含本地持仓跟踪器与研究笔记工具

## 适用场景

- 让 Claude 比较两家印度上市公司的关键财务比率
- 按自定义条件筛选低负债高 ROCE 的股票
- 对特定公司的年报或财报电话会议记录提问
- 本地跟踪个人持仓盈亏

## 场景标签

`RAG` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L3: An MCP (Model Context Protocol) server that gives Claude live access to Screener.in, NSE, and MCX data — turning Cla
> L12: `screener-mcp` connects Claude (Claude Code, Claude Desktop, or any MCP client) to Indian equity data: company fina
> L29: claude mcp add screener -s user -- uvx --from 'screener-mcp[ai]' screener-mcp

## 星数曲线

```mermaid
xychart-beta
    title "LogeshR15/screener-mcp 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 40
    line [29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 39]
```

2026-11-27 29 → 2026-12-26 39（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8a2899ddab6b` · [字段定义](../../DATASET.md)*
