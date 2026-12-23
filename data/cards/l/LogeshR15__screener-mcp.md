# LogeshR15/screener-mcp

⭐ 37 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/LogeshR15/screener-mcp) · [官网](https://logeshr15.github.io/screener-mcp/) · 个人维护

**把 Claude 接入印度股市数据的 MCP 服务器**

一个 MCP (Model Context Protocol) 服务器，向 Claude Code、Claude Desktop 及任意 MCP 客户端提供 Screener.in、NSE、MCX 的实时数据接口，共 30 个工具，覆盖公司财务、选股筛选、年报与业绩电话会文档问答（本地 RAG）、NSE 公告、大宗交易与本地持仓跟踪。需通过 uv/uvx 或 pip 安装，注册 Screener.in 账号后解锁基本面筛选；[ai] 可选扩展会增加约 1–6GB 依赖。分析由 Claude 完成，本服务器负责抓取与规范化数据。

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

- 30 个 MCP 工具：公司研究、筛选、公告、大宗交易、组合跟踪等
- 年报与电话会议的本地 RAG 文档问答（需 [ai] 扩展）
- 规则红旗检查与行业估值/护城河代理指标
- 两个内置 prompt 工作流（deep_dive / value_screen）

## 适用场景

- 让 Claude 对比多家印度上市公司的关键财务比率
- 用自然语言跑自定义选股条件与主题筛选
- 就年报和业绩电话会内容向 Claude 提问
- 本地私下跟踪持仓与实时盈亏

## 场景标签

`文档问答` `RAG` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L3: An MCP (Model Context Protocol) server that gives Claude live access to Screener.in, NSE, and MCX data — turning Cla
> L12: `screener-mcp` connects Claude (Claude Code, Claude Desktop, or any MCP client) to Indian equity data: company fina
> L107: `screener-mcp` fetches and normalizes the data; Claude does the analysis and explains it in plain language.

## 星数曲线

```mermaid
xychart-beta
    title "LogeshR15/screener-mcp 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 27 --> 38
    line [28, 29, 30, 31, 32, 33, 34, 35, 36, 37]
```

2026-11-24 28 → 2026-12-23 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `11cbd9c69ab6` · [字段定义](../../DATASET.md)*
