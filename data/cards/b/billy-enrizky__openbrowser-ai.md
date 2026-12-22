# billy-enrizky/openbrowser-ai

⭐ 457 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**面向开发者的 LLM 驱动浏览器自动化框架**

基于 CDP 直连与 CodeAgent 架构的浏览器自动化框架：LLM 在持久命名空间中编写并执行 Python 代码，完成网页导航、交互与信息抽取。支持 15 家 LLM 提供商、MCP 服务器接入 Claude Desktop/Claude Code 等 AI 助手、批量抓取、工作流录制与视频导出、CAPTCHA 检测与可选人机交接求解。提供 CLI 守护进程与插件系统；托管云端版（Cookie 保存、定时任务）需加入等待名单。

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

- CodeAgent 架构：LLM 编写 Python 代码在持久命名空间执行
- 15 家 LLM 提供商接入，含本地 Ollama 与 AWS Bedrock
- MCP Server 支持Claude Desktop/Claude Code/Codex 等客户端
- CAPTCHA 本地检测与可选交互式点击/音频求解（2Captcha/CapSolver）

## 适用场景

- 自动抓取电商商品信息等网页数据
- 自动填写表单、预订机票等重复性网页操作
- 通过 MCP 把浏览器自动化接入 AI 助手工作流
- 录制并导出浏览器会话为 Jupyter 笔记本或爬虫代码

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
    x-axis ["2026-11-23", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 262 --> 474
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 457]
```

2026-11-23 279 → 2026-12-22 457（+178）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `218ebe00bfe8` · [字段定义](../../DATASET.md)*
