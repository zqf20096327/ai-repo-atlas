# billy-enrizky/openbrowser-ai

⭐ 453 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**LLM 写 Python 代码驱动的浏览器自动化框架**

基于 CDP 直连与 CodeAgent 架构的浏览器自动化框架：LLM 在持久命名空间中编写并执行 Python 代码，完成网页导航、交互与信息抽取。提供 MCP Server 供 Claude Desktop/Claude Code 等助手调用、CLI 守护进程、批量抓取、会话录制与回放、CAPTCHA 检测与可选人工/服务商交接。支持 15 家 LLM 提供商，自动检测本地 Chromium 系浏览器，无需单独安装浏览器；提供托管云版 waiting list。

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

- CodeAgent 架构：LLM 写 Python 代码在持久命名空间中执行
- 原生 CDP 通信与批量抓取（scrape_pages，有界并发）
- MCP Server 支持 Claude Desktop、Claude Code、Codex 等客户端
- 工作流录制可回放并导出为 Jupyter notebook 或爬虫代码

## 适用场景

- 自动抓取电商商品页面数据
- 自动填写网页表单或预订机票
- 为 AI 助手接入浏览器操作 MCP 能力
- 录制并回放浏览器工作流生成爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` `工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L48: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L53: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 262 --> 467
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450]
```

2026-11-17 279 → 2026-12-16 450（+171）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `d9d61500b49d` · [字段定义](../../DATASET.md)*
