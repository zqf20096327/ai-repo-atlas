# billy-enrizky/openbrowser-ai

⭐ 279 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**让 LLM 写代码驱动浏览器的自动化框架**

OpenBrowser 是一个浏览器自动化框架：结合 CDP（Chrome DevTools Protocol）直连与 CodeAgent 架构，由 LLM 在持久命名空间中生成并执行 Python 代码，完成网页导航、交互与信息抽取。提供 CLI 守护进程、批量抓取、无浏览器 HTTP 模式、工作流录制回放、视频录制、MCP Server 及 Claude Code 插件（8 个引导技能）。安装需 Python 3.12+，自动检测本机 Chromium 系浏览器；托管云版（仪表盘/定时任务）需加入等待名单。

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

- CodeAgent 架构：LLM 在持久命名空间写 Python 代码驱动浏览器
- 15 个 LLM 提供商接入（含 Ollama 本地模型），MCP Server 支持 Claude Desktop/Claude Code 等
- 批量抓取与 --no-browser 纯 HTTP 模式，JSON/JSONL 输出
- 工作流录制可导出为 Jupyter notebook 或 API 爬虫代码

## 适用场景

- 自动抓取电商商品信息
- 让 AI 自动完成表单填写与流程操作
- 通过 Claude 等 MCP 客户端调用浏览器自动化
- 录制浏览器操作并回放或导出为爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L32: OpenBrowser is a framework for intelligent browser automation. It combines direct CDP communication with a CodeAgen
> L42: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L46: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-11", "2026-11-14", "2026-12-04"]
    y-axis "stars" 278 --> 281
    line [279, 280, 279, 280, 279, 279]
```

2026-11-01 279 → 2026-12-04 279（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `21cf4a242291` · [字段定义](../../DATASET.md)*
