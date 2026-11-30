# brightdata/brightdata-mcp

⭐ 2,741 · JavaScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/brightdata/brightdata-mcp) · [官网](https://brightdata.com/) · 组织维护

**给 AI agent 提供网页搜索、抓取与浏览器自动化的 MCP 服务器**

Bright Data 出品的 Model Context Protocol 服务器，向 AI agent 与 LLM 客户端开放 30+ 工具：网页搜索（Bing/Google）、URL 抓取为 Markdown/HTML/JSON-LD、1200+ 预构建站点抓取器的结构化 JSON 输出、远程浏览器自动化，以及向 ChatGPT 发送提示并回收回答文本。工具按分组加载以控制上下文占用。支持托管远程服务器（URL 即用）与本地 npx 实例两种部署；每账户每月 5,000 次免费请求，超出后按量计费，依赖 Bright Data 账户 API token。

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

- 30+ 工具覆盖搜索、抓取、结构化数据、浏览器自动化
- 1200+ 预构建抓取器返回 JSON，无需解析 HTML
- 支持托管远程与本地 npx 两种部署方式
- 工具分组（GROUPS/TOOLS）按需加载以减少上下文占用

## 适用场景

- 让 coding agent 实时查询 npm/PyPI/GitHub 包与仓库数据
- 用 live web 数据回答时效性问题而非仅靠训练数据
- 采集电商价格、社交媒体指标等结构化数据做市场分析
- 替换 agent 内置的搜索与 fetch 工具，处理需 JS 渲染的页面

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L7:  Web search, page scraping, structured data extraction, and browser automation for AI agents and LLMs over the Model
> L26: The Bright Data MCP server gives AI agents real-time access to public web data. It exposes **30 tools** covering:
> L35: Two deployment options: a hosted remote server (one URL, no installation) or a local instance via `npx @brightdata/

## 星数曲线

```mermaid
xychart-beta
    title "brightdata/brightdata-mcp 星数(近 25 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 2681 --> 2746
    line [2691, 2693, 2695, 2696, 2698, 2703, 2686, 2715, 2718, 2722, 2724, 2726, 2727, 2729, 2728, 2730, 2733, 2732, 2733, 2734, 2738, 2739, 2740, 2741, 2741]
```

2026-10-28 2,691 → 2026-11-30 2,741（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `95b2e77bec7e` · [字段定义](../../DATASET.md)*
