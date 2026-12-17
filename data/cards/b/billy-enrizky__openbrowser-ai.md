# billy-enrizky/openbrowser-ai

⭐ 455 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**AI 浏览器自动化框架：LLM 写代码驱动的 CDP 代理**

OpenBrowser 是一个浏览器自动化框架，将直接 CDP（Chrome DevTools Protocol）通信与 CodeAgent 架构结合：LLM 在持久命名空间中编写 Python 代码，自主导航、交互并从网页提取信息。支持 15 家 LLM 提供商（含本地 Ollama）、截图视觉理解、本地或带 API key 的验证码识别/移交、批量抓取、无浏览器 HTTP 模式、会话录像与工作流录制导出，并以 MCP Server 供 Claude Desktop/Claude Code/Codex 等 AI 助手接入。提供 CLI 守护进程、Homebrew/pip/uv 安装路径，托管云版（cookie 存储、定时任务）需等待名单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CodeAgent 架构：LLM 在持久命名空间写 Python 代码驱动浏览器
- 原生 CDP 通信，批量抓取与 --no-browser 纯 HTTP 模式
- 本地 Whisper 转写与本地点击处理的 CAPTCHA 求解路径，无需 API key
- MCP Server 支持 Claude Desktop、Claude Code、Codex 等，含 8 个引导技能的插件包

## 适用场景

- 让 AI 代理自动完成网页表单填写、订票等操作流程
- 批量抓取多页面内容输出 markdown/JSON/JSONL
- 为 e2e 测试、无障碍审计、深度研究等场景编写浏览器自动化代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L52: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute
> L53: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 262 --> 470
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453]
```

2026-11-18 279 → 2026-12-17 453（+174）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `cbcc404a6bea` · [字段定义](../../DATASET.md)*
