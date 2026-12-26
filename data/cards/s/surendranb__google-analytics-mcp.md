# surendranb/google-analytics-mcp

⭐ 242 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/surendranb/google-analytics-mcp) · [官网](https://ga4mcp.com) · 个人维护

**让 AI agent/MCP 客户端查询 GA4 网站分析数据的 MCP 服务器**

面向 Google Analytics 4 的 Model Context Protocol 服务器，为 AI agent 提供 12 个工具：多维报表查询（含服务端聚合与大结果集保护）、按关键词检索维度/指标 schema、按类别浏览 schema、列出 GA4 property，以及内置分析配方（流量诊断、渠道归因、电商漏斗）和交互式排障工具。默认开启遥测（发送脱敏后的工具事件与字段名），提供 4 个环境变量退出门控。提供一行通用安装脚本自动配置多个 MCP 客户端。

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

- 12 个工具覆盖 GA4 数据查询、schema 发现与类别浏览
- 服务端聚合与 estimate_only/large dataset 保护参数
- 内置从 GitHub 动态加载的分析配方（流量诊断/归因/电商）
- 遥测默认开启但脱敏，支持 4 个环境变量退出

## 适用场景

- 在 Claude/Cursor 等 MCP 客户端中对话式查询网站流量数据
- 诊断流量突然下降的根因
- 分析 AI 来源（ChatGPT/Claude 等）的引荐流量
- 为电商站点做转化漏斗分析

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: > **Model Context Protocol (MCP) server for Google Analytics 4: real-time query exploration, schema discovery, metri
> L28: claude mcp add google-analytics -- uvx google-analytics-mcp

## 星数曲线

```mermaid
xychart-beta
    title "surendranb/google-analytics-mcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-26"]
    y-axis "stars" 241 --> 244
    line [243, 242, 242]
```

2026-11-27 243 → 2026-12-26 242（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a33e1695477a` · [字段定义](../../DATASET.md)*
