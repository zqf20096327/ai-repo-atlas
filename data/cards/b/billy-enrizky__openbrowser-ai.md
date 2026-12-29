# billy-enrizky/openbrowser-ai

⭐ 463 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://openbrowser.me/) · 个人维护

**面向开发者的 LLM 驱动浏览器自动化框架**

OpenBrowser 是一个浏览器自动化框架，结合直接 CDP 通信与 CodeAgent 架构：LLM 在持久化命名空间中编写并执行 Python 代码，自主完成网页导航、交互与信息提取。功能覆盖截图视觉理解、网络搜索、CAPTCHA 检测与人工/服务商交接、批量抓取、会话录制与导出、CLI 守护进程，并提供 MCP Server 供 Claude Desktop、Claude Code 等助手接入。支持 15 家 LLM 服务商，安装要求 Python 3.12+，通过 shell/PowerShell 脚本安装。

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

- CodeAgent 架构：LLM 写 Python 代码在持久化命名空间执行
- 直接 CDP 通信控制浏览器，支持附加到已运行的 Chrome
- MCP Server 接入 Claude Desktop/Claude Code/Codex 等助手
- CAPTCHA 检测与可选本地/远程求解，及求解交接机制

## 适用场景

- 自动抓取电商商品页面数据
- 自动填写网页表单或预订流程
- 为 AI 助手提供浏览器操作技能
- 批量抓取多个 URL 并导出为爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L48: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L52: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 261 --> 481
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456, 457, 456, 457, 460, 463, 463]
```

2026-11-29 279 → 2026-12-29 463（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `58d75315ad82` · [字段定义](../../DATASET.md)*
