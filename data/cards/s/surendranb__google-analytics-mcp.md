# surendranb/google-analytics-mcp

⭐ 242 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/surendranb/google-analytics-mcp) · [官网](https://ga4mcp.com) · 个人维护

**让 AI agent/MCP 客户端查询 Google Analytics 4 数据的 MCP 服务器**

面向 Google Analytics 4 的 Model Context Protocol 服务器，通过 MCP 工具向 AI agent 提供网站流量与用户行为数据的查询能力：包含多维报表（get_ga4_data）、schema 搜索与分类浏览、账号/属性/数据流列表，以及经 GA4_ENABLE_ADMIN_WRITES 门控的属性与数据流创建等写操作。默认只读，写操作默认关闭；内置遥测（可环境变量退出），并从 GitHub 动态加载流量诊断、渠道归因、电商分析等分析配方。以 PyPI 包分发，提供一键安装脚本配置多个 MCP 客户端。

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

- 16 个 MCP 工具：多维报表、schema 发现、账号/属性/数据流管理
- 写操作默认关闭，需 GA4_ENABLE_ADMIN_WRITES=1 显式启用
- 内置流量诊断、渠道归因、电商分析、AI 引荐流量分析等技能配方
- 遥测默认开启，凭据不发送，提供 DO_NOT_TRACK 等退出开关

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端直接查询 GA4 流量与行为数据
- 通过 MCP 工具调用完成新站点的 GA4 属性与数据流开通
- 诊断流量突降、做渠道归因与转化漏斗分析
- 追踪来自 ChatGPT、Claude、Perplexity、Gemini 的引荐流量

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: # Google Analytics 4 (GA4) MCP Server 📊
> L5: > **Model Context Protocol (MCP) server for Google Analytics 4: real-time query exploration, schema discovery, metri
> L84: |`get_ga4_data`|`dimensions` (list), `metrics` (list), `date_range_start` (str), `date_range_end` (str), `dimension

## 星数曲线

```mermaid
xychart-beta
    title "surendranb/google-analytics-mcp 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 241 --> 243
    line [242, 242]
```

2026-12-03 242 → 2027-01-02 242（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6c3742b7fb1f` · [字段定义](../../DATASET.md)*
