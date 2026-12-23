# tinyfish-io/tinyfish-web-agent-integrations

⭐ 64 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tinyfish-io/tinyfish-web-agent-integrations) · [官网](https://docs.tinyfish.ai) · 组织维护

**将 TinyFish 网页代理工具接入各类 AI 代理与工作流平台**

该仓库汇集 TinyFish 网页工具与各代理/工作流平台的集成包：为 Claude、Grok、Kiro 等助手提供托管 MCP 工具与技能，为 Mastra、LangChain、LlamaIndex、Pydantic AI 等框架提供 npm/PyPI 包，另含 n8n 社区节点与 Dify 插件。提供 Search、Fetch、Web Agent、远程 Browser、Monitoring 五类能力，Web Agent 接收 URL 与目标后自动浏览、点击、填表并返回结果。需绑定 TinyFish 账号（API key 或浏览器登录），Search/Fetch 有每日免费额度，自动化与浏览器会话消耗钱包额度。MIT 许可。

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

- 五类工具：Search / Fetch / Web Agent / 远程 Browser / 定时 Monitoring
- 覆盖 MCP 客户端、代理框架、后端与工作流平台的十余种集成包
- Web Agent 支持同步、异步与流式运行及 run 管理
- 远程浏览器可通过 Playwright/Puppeteer/CDP 直接控制，支持保存登录态

## 适用场景

- 在 LangGraph/LangChain 代理中加入网页搜索与页面抓取工具
- 用 n8n 工作流定时抓取商品价格并写入 Google Sheets
- 让代理以目标驱动方式操作需登录的网站完成任务

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Bring TinyFish's web tools into your AI agents and automated workflows.
> L28: |Mastra|`@tiny-fish/mastra`: Search, Fetch and Web Agent tools for Mastra agents, plus `TinyFishBrowser`, a Mastra 
> L60: Search and Fetch are free within daily allowances. Automation, browser sessions, and monitor checks draw from your 

## 星数曲线

```mermaid
xychart-beta
    title "tinyfish-io/tinyfish-web-agent-integrations 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-23"]
    y-axis "stars" 51 --> 65
    line [52, 53, 54, 55, 56, 57, 59, 60, 62, 64, 64]
```

2026-11-24 52 → 2026-12-23 64（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5685f40ba156` · [字段定义](../../DATASET.md)*
