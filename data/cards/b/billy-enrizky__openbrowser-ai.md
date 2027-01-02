# billy-enrizky/openbrowser-ai

⭐ 469 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://openbrowser.me/) · 个人维护

**用 LLM 写代码驱动 CDP 的浏览器自动化框架**

OpenBrowser 是一个浏览器自动化框架，结合 Chrome DevTools Protocol 直连通信与 CodeAgent 架构：LLM 在持久命名空间中编写并执行 Python 代码，完成网页导航、交互与信息提取。功能包括截图视觉理解、CAPTCHA 检测与可选人工/远程交接、批量的多 URL 抓取、会话录制回放并导出为 Jupyter notebook 或爬虫代码、ffmpeg 视频录制、MCP Server 接入 Claude Desktop 等助手，以及含 8 个引导技能的 Claude Code 插件包。安装脚本要求 Python 3.12+，依次尝试 uv/pipx/pip。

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

- CodeAgent 架构：LLM 在持久命名空间编写 Python 代码驱动浏览器
- 15 个 LLM Provider 支持，含 Ollama 等本地后端
- CAPTCHA 本地检测与人工交接、本地 Whisper 音频识别路径
- MCP Server 与 Claude Code 插件（8 个技能）、会话录制导出 notebook

## 适用场景

- 批量抓取多 URL 网页数据
- 自动填写表单、预订机票等网页操作流程
- 为 Claude Desktop/Claude Code 提供浏览器控制能力
- 录制并回放浏览器工作流生成爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L44: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L58: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute
> L59: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 261 --> 486
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456, 457, 460, 463, 465, 466, 468, 468]
```

2026-12-03 279 → 2027-01-02 468（+189）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `7dcb9ca5edb0` · [字段定义](../../DATASET.md)*
