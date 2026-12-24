# billy-enrizky/openbrowser-ai

⭐ 457 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**用 LLM 写代码驱动的智能浏览器自动化框架**

OpenBrowser 是一个浏览器自动化框架：通过 CDP 直接与 Chrome 通信，采用 CodeAgent 架构，由 LLM 在持久命名空间中编写并执行 Python 代码，自主完成页面导航、交互与信息抽取。功能涵盖原生网页搜索、截图视觉理解、CAPTCHA 检测与人机交接、CLI 常驻守护进程、批量抓取、会话录制回放与视频录制；支持 15 家 LLM 提供商，并通过 MCP Server 接入 Claude Desktop/Claude Code 等 AI 助手。安装需 Python 3.12+，提供 macOS/Linux/Windows 安装脚本。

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

- CodeAgent 架构：LLM 在持久命名空间中编写 Python 代码操作浏览器
- 直接 CDP 通信与截图视觉理解（Vision 支持）
- CAPTCHA 本地检测与人工/付费服务交接，音频挑战本地 Whisper 转写
- MCP Server 接入 Claude Desktop、Claude Code、Codex 等客户端

## 适用场景

- 自动抓取电商商品信息等批量网页数据
- 自动填写表单、预订机票等重复性网页操作
- 把浏览器自动化能力通过 MCP 接入自己的 AI 助手
- 录制并回放浏览器工作流，导出为 notebook 或爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L52: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute
> L53: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24"]
    y-axis "stars" 262 --> 474
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456]
```

2026-11-24 279 → 2026-12-24 456（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `84a8bc958c50` · [字段定义](../../DATASET.md)*
