# billy-enrizky/openbrowser-ai

⭐ 280 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**给开发者的 LLM 驱动浏览器自动化框架，用 CDP 执行代码完成任务**

OpenBrowser 是一个浏览器自动化框架，将直接的 CDP（Chrome DevTools Protocol）通信与 CodeAgent 架构结合：LLM 在持久化命名空间中编写 Python 代码来导航、交互和抽取网页信息。提供 CLI 守护进程、MCP Server（面向 Claude Desktop/Claude Code 等客户端）、批量抓取、工作流录制回放、视频录制与插件系统，支持 15 家 LLM 提供商与本地模型。需 Python 3.12+，浏览器自动检测已装 Chromium 系浏览器，托管云版（cookie 保存、定时任务）需加入等待名单。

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

- CodeAgent 架构：LLM 在持久化 Jupyter 式命名空间编写 Python 代码
- 直接 CDP 通信与显式生命周期状态（typed phases）
- MCP Server 支持 Claude Desktop、Claude Code、Codex、OpenCode
- 15 家 LLM 提供商，含 Ollama 等本地模型，本地模型无需托管 API key

## 适用场景

- 自动抓取电商商品页面数据
- 自动化填写网页表单
- 录制浏览器操作流程并导出为 Jupyter notebook 或爬虫代码
- 把浏览器自动化能力通过 MCP 接入 AI 助手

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
    x-axis ["2026-11-02", "2026-11-06", "2026-11-11", "2026-11-14", "2026-12-05"]
    y-axis "stars" 278 --> 281
    line [280, 279, 280, 279, 280]
```

2026-11-02 280 → 2026-12-05 280（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1f3546bdb783` · [字段定义](../../DATASET.md)*
