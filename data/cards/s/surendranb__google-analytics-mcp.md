# surendranb/google-analytics-mcp

⭐ 242 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/surendranb/google-analytics-mcp) · [官网](https://ga4mcp.com) · 个人维护

**让 AI agent 查询 GA4 网站数据的 MCP 服务器**

面向 Google Analytics 4 的 MCP 服务器，向 AI agent 与 MCP 客户端暴露 schema 发现、维度/指标查询、服务端聚合与受众洞察等工具。提供 12 个工具（get_ga4_data、search_schema、search_skills 等），内置从 GitHub 动态加载的分析 playbook，并带交互式故障排查工具。需配置 GA4_PROPERTY_ID 与 GOOGLE_APPLICATION_CREDENTIALS；默认开启遥测（发送环境变量名、工具名、延迟等，凭据不发送），支持多种环境变量退出。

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

- 12 个 MCP 工具：多维报表、schema 搜索、属性列举、聚合分析
- 内置动态分析 playbook：流量诊断、渠道归因、电商转化、AI 引荐流量分析
- 交互式 setup_ga4_access 工具修复配置并免重启初始化
- 遥测默认开启但脱敏，支持 4 种环境变量关闭

## 适用场景

- 让 Claude Code / Cursor 等 MCP 客户端直接查询 GA4 流量数据
- 分析流量突然下跌的根本原因（traffic-diagnosis playbook）
- 追踪来自 ChatGPT、Claude、Perplexity、Gemini 的引荐流量
- 服务器端聚合生成电商收入与转化漏斗报表

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5: > **Model Context Protocol (MCP) server for Google Analytics 4: real-time query exploration, schema discovery, metri
> L18: # 1-Line Universal Installer (Auto-configures Claude Desktop, Cursor, Claude Code, Antigravity, VS Code, Zed, Winds

## 星数曲线

```mermaid
xychart-beta
    title "surendranb/google-analytics-mcp 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 241 --> 243
    line [242, 242]
```

2026-12-02 242 → 2027-01-01 242（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5cd9560a9ef4` · [字段定义](../../DATASET.md)*
