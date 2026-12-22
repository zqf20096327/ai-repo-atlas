# billy-enrizky/openbrowser-ai

⭐ 457 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**开发者的 AI 浏览器自动化框架：LLM 写 Python 代码驱动 Chrome**

基于 CDP（Chrome DevTools Protocol）直连与 CodeAgent 架构的浏览器自动化框架：LLM 在持久化命名空间中编写并执行 Python 代码，自主完成页面导航、交互与信息提取。功能覆盖原生网页搜索、截图视觉理解、CAPTCHA 检测与交接（本地 interactive 点击或 2Captcha/CapSolver 远程求解）、CLI 守护进程与批量抓取、会话录制回放（可导出 Jupyter notebook）、视频录制、插件系统（8 个引导技能），并提供 MCP Server 供 Claude Desktop/Claude Code 等 AI 助手接入。安装脚本要求 Python 3.12+，通过 uv/pipx/pip 完成；托管云版（cookie 保存、定时任务）需加入 waitlist。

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

- CodeAgent 架构：LLM 在持久化 Python 命名空间写代码操作浏览器
- 接入 15 家 LLM 提供商（OpenAI、Anthropic、Ollama、DeepSeek 等）
- CAPTCHA 检测、等待与求解（本地无 key 或 2Captcha/CapSolver）
- MCP Server 支持 Claude Desktop/Claude Code/Codex 等 AI 助手接入

## 适用场景

- 自动抓取电商商品信息等网页数据
- 自动填写表单、预订机票等重复性网页操作
- 把浏览器自动化能力通过 MCP 接入自己的 AI 助手
- 录制并回放浏览器工作流，导出为 notebook 或爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L48: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L52: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `43dd5e80bfcf` · [字段定义](../../DATASET.md)*
