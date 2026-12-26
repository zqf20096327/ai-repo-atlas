# billy-enrizky/openbrowser-ai

⭐ 460 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**开发者用 LLM 写代码驱动 CDP 的浏览器自动化框架**

OpenBrowser 是一个浏览器自动化框架，结合 Chrome DevTools Protocol 直连与 CodeAgent 架构：LLM 在持久命名空间中编写 Python 代码，自主完成网页导航、交互与信息提取。提供 CLI 守护进程、批量抓取、会话录制（笔记本/视频）、MCP Server 接入 Claude Desktop 等 AI 助手、CAPTCHA 检测与人机交接机制，并通过插件系统提供 8 个引导式技能。安装需 Python 3.12+，提供 macOS/Linux/Windows 安装脚本。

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

- CodeAgent 架构：LLM 在持久 Jupyter 式命名空间写 Python 代码操作浏览器
- 原生 CDP 直连通信与截图视觉理解
- MCP Server 支持 Claude Desktop、Claude Code、Codex、OpenCode 等客户端
- CAPTCHA 本地检测分类与交互式人工交接，支持多种验证码类型的求解通道

## 适用场景

- 自动化抓取电商商品页数据
- 自动填写表单或预订流程
- 为 AI 助手接入浏览器操作能力
- 录制并回放浏览器工作流导出为爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L48: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L53: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 261 --> 478
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456, 457, 460]
```

2026-11-26 279 → 2026-12-26 460（+181）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `3f81d2635a7a` · [字段定义](../../DATASET.md)*
