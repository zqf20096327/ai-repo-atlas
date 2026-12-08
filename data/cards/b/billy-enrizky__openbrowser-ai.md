# billy-enrizky/openbrowser-ai

⭐ 290 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**开发者用 LLM 编写代码驱动 CDP 实现浏览器自动化的框架**

OpenBrowser 是一个浏览器自动化框架，将 Chrome DevTools Protocol 直连与 CodeAgent 架构结合：LLM 在持久命名空间中编写并执行 Python 代码，以导航、交互并从网页提取信息。提供 CLI 守护进程、MCP Server（面向 Claude Desktop/Claude Code 等）、批量抓取、无浏览器 HTTP 模式、会话录制（Jupyter/视频）、插件与技能包，支持 15 家 LLM 提供商；托管版云平台含 cookie 存储与定时任务，需加入等候名单。安装覆盖 brew/pip/uv/pipx/源码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CodeAgent 架构：LLM 在持久 Jupyter 式命名空间写 Python 代码驱动浏览器
- MCP Server 支持 Claude Desktop、Claude Code、Codex 等 AI 助手接入
- 批量抓取 scrape_pages 支持并发上限与 JSONL 输出，含无浏览器 HTTP 模式
- 工作流可录制并回放，导出为 Jupyter notebook 或 API 爬虫代码

## 适用场景

- 用自然语言任务让 agent 自动导航、填表并抓取网页数据
- 为 Claude Desktop/Claude Code 等助手配置浏览器操作 MCP 工具
- 批量抓取多个 URL 并输出结构化 JSON/JSONL 结果
- 录制浏览器操作流程并导出为可复用的 notebook 或爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L32: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L46: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute
> L47: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-14", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 278 --> 291
    line [279, 280, 279, 280, 290, 290]
```

2026-11-08 279 → 2026-12-08 290（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `1a052d17a875` · [字段定义](../../DATASET.md)*
