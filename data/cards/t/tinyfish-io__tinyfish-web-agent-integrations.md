# tinyfish-io/tinyfish-web-agent-integrations

⭐ 62 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/tinyfish-io/tinyfish-web-agent-integrations) · [官网](https://docs.tinyfish.ai) · 组织维护

**为 AI agent 与自动化平台接入 TinyFish 网页工具的集成仓库**

该仓库汇集 TinyFish 托管网页工具与各 agent 框架、自动化平台的连接层，覆盖 Claude/Grok/Kiro 等 AI 助手、LangChain/Google ADK 框架、Convex 后端、Dify/n8n 工作流平台。提供的工具包括搜索、页面读取（Markdown/HTML/JSON）、目标驱动的 Web Agent、远程浏览器会话（Playwright/Puppeteer/CDP）与定时监控。部分集成经 MCP 适配器接入，需绑定 TinyFish 账号或 API key；Search/Fetch 有每日免费额度，自动化与浏览器会话消耗钱包余额。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类工具：Search、Fetch、Web Agent、Browser 会话、定时 Monitoring
- MCP 托管工具与 skills 覆盖 Claude 多端及自建 MCP 客户端
- Web Agent 接收 URL 与目标，自动导航、点击、填表并返回结果
- 远程浏览器支持 Playwright/Puppeteer/CDP 客户端与已登录浏览器配置

## 适用场景

- 在 n8n 工作流中抓取商品价格并存入 Google Sheets
- 让 Claude 等助手执行网页搜索、内容抽取与站点自动化
- 为需登录的站点保存浏览器配置以完成自动化任务
- 按计划监控页面或搜索主题并通过 webhook 推送结果

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Bring TinyFish's web tools into your AI agents and automated workflows.
> L9: High-level diagram: agents and workflows call the integrations in this repository, which connect to TinyFish's hoste
> L55: Search and Fetch are free within daily allowances. Automation, browser sessions, and monitor checks draw from your 

## 星数曲线

```mermaid
xychart-beta
    title "tinyfish-io/tinyfish-web-agent-integrations 星数(近 11 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 50 --> 63
    line [51, 52, 53, 54, 55, 56, 57, 59, 60, 62, 62]
```

2026-11-19 51 → 2026-12-18 62（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `4725b0a19e91` · [字段定义](../../DATASET.md)*
