# billy-enrizky/openbrowser-ai

⭐ 421 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**面向开发者的 LLM 驱动浏览器自动化框架：生成代码操作网页**

OpenBrowser 是一个浏览器自动化框架，将 CDP（Chrome DevTools Protocol）直连通信与 CodeAgent 架构结合：LLM 在持久命名空间中编写 Python 代码来导航、交互并从网页提取信息。提供 CLI、MCP Server（供 Claude Desktop/Claude Code 等客户端接入）、批量抓取、工作流录制与视频录制、插件系统，以及带 VNC 流与定时任务的云平台。支持 15 个 LLM 提供商，自动检测本地 Chromium 系浏览器，无需单独安装浏览器。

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

- CodeAgent 架构：LLM 编写 Python 代码在持久命名空间中执行浏览器自动化
- 原生 DDGS 网页搜索客户端（CLI/API/CodeAgent/MCP 均可用）
- MCP Server 适配 Claude Desktop、Claude Code、Codex 等客户端
- 工作流录制可导出 Jupyter notebook 或 API 爬虫代码

## 适用场景

- 自动抓取电商商品数据（如 Walmart）
- 自动填写表单和预订机票等网页操作流程
- 让 Claude Code 等 AI 客户端通过 MCP 控制浏览器
- 批量并发抓取多个 URL 并输出 JSON/JSONL

## 场景标签

`浏览器自动化` `网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L30: **AI-powered browser automation using CodeAgent and CDP (Chrome DevTools Protocol)**
> L32: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L46: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 7 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 267 --> 417
    line [280, 279, 280, 290, 334, 379, 405]
```

2026-11-13 280 → 2026-12-12 405（+125）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `ed638591c3b7` · [字段定义](../../DATASET.md)*
