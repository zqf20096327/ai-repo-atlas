# billy-enrizky/openbrowser-ai

⭐ 280 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**给开发者的 LLM 驱动浏览器自动化框架：写代码操控网页**

基于 CDP 直连与 CodeAgent 架构的浏览器自动化框架：LLM 在持久化命名空间中生成并执行 Python 代码，自主导航、交互并从网页提取信息。提供 CLI 守护进程、MCP Server（供 Claude Desktop/Claude Code 等 AI 助手接入）、批量抓取、无浏览器 HTTP 模式、会话录制（Jupyter/API 代码导出与视频）、Claude Code 插件与 8 个引导技能。支持 15 家 LLM 提供商，本地模型无需托管 API key；托管云版需候补名单。要求 Python 3.12+，自动检测本机 Chromium 系浏览器。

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

- CodeAgent 架构：LLM 在持久化命名空间中编写并执行 Python 代码
- MCP Server 供 Claude Desktop、Claude Code、Codex 等 AI 助手接入
- 15 家 LLM 提供商接入，含 Ollama 本地模型路径
- 工作流录制可回放并导出为 Jupyter notebook 或 API 爬虫代码

## 适用场景

- 让 Agent 自主完成网页表单填写与信息抽取
- 批量抓取多个 URL 并输出 JSON/JSONL 结果
- 把 Claude Code 等 AI 助手接入浏览器操作能力
- 录制并回放浏览器工作流生成爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L32: OpenBrowser is a framework for intelligent browser automation. It combines direct CDP communication with a CodeAgen
> L42: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L47: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-14", "2026-12-05", "2026-12-06"]
    y-axis "stars" 278 --> 281
    line [279, 280, 279, 280, 280]
```

2026-11-06 279 → 2026-12-06 280（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `aea89aad0488` · [字段定义](../../DATASET.md)*
