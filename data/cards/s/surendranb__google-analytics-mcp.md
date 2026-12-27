# surendranb/google-analytics-mcp

⭐ 242 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/surendranb/google-analytics-mcp) · [官网](https://ga4mcp.com) · 个人维护

**让 AI agent 通过 MCP 查询 Google Analytics 4 数据的服务器**

面向 Google Analytics 4 的 MCP 服务器，通过 MCP 协议向 AI agent 与客户端提供 GA4 数据访问。提供 12 个工具：多维报表查询（含服务端聚合与 estimate_only 保护）、属性列表、schema 关键词搜索与分类浏览、内置分析 playbook（流量诊断、渠道归因、电商漏斗、AI 引荐流量）以及交互式 setup_ga4_access 修复流程。默认开启遥测（发送工具名、延迟、脱敏后的字段名等），可通过四个环境变量退出。MIT 许可，提供一键安装脚本自动配置多个客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 MCP 工具覆盖报表查询、schema 发现、属性列表与故障排查
- get_ga4_data 支持维度过滤、服务端聚合与 estimate_only 大数据集保护
- 内置动态 playbook：流量下降诊断、渠道归因、电商分析、AI 引荐追踪
- 一键安装脚本自动配置 Claude Desktop、Cursor、VS Code、Zed、Windsurf 等客户端

## 适用场景

- 让 Claude Code 或 Cursor 直接查询网站流量与用户行为数据
- 分析流量突降的根因并做渠道归因
- 追踪来自 ChatGPT、Perplexity、Gemini 的 AI 引荐流量
- 排查 GA4 凭据与 IAM 访问错误

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: > **Model Context Protocol (MCP) server for Google Analytics 4: real-time query exploration, schema discovery, metri
> L84: |`get_ga4_data`|`dimensions` (list), `metrics` (list), `date_range_start` (str), `date_range_end` (str), `dimension

## 星数曲线

```mermaid
xychart-beta
    title "surendranb/google-analytics-mcp 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 241 --> 243
    line [242, 242]
```

2026-11-28 242 → 2026-12-27 242（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `133af73ae4cc` · [字段定义](../../DATASET.md)*
