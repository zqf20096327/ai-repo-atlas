# billy-enrizky/openbrowser-ai

⭐ 421 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**LLM 写 Python 代码驱动 CDP 的浏览器自动化框架**

OpenBrowser 是一个浏览器自动化框架，结合 Chrome DevTools Protocol 直连通信与 CodeAgent 架构：LLM 在持久化命名空间中编写并执行 Python 代码，自主完成网页导航、交互与信息提取。提供 CLI 守护进程、批量抓取、无浏览器 HTTP 模式、工作流录制回放（可导出 Jupyter notebook）、视频录制、MCP Server 接入 Claude Desktop/Claude Code 等助手，以及含 8 个技能的插件包。CodeAgent 功能需安装 [agent] extra 并配置对应 provider 的 API key；CAPTCHA 求解为 opt-in 且依赖外部打码服务密钥。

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

- CodeAgent 架构：LLM 在类 Jupyter 持久命名空间写 Python 代码驱动浏览器
- 直连 CDP 协议，支持显式生命周期状态与 typed 阶段报告
- MCP Server 模式可接入 Claude Desktop、Claude Code、Codex 等 AI 助手
- 支持 15 个 LLM provider 与本地模型（无需托管 API key）

## 适用场景

- 批量抓取多个商品页并导出 JSON/JSONL 结果
- 让 AI 助手通过 MCP 代为完成表单填写、抢票等网页操作
- 录制浏览器会话并回放或导出为爬虫代码/notebook
- 做网页可访问性审计与端到端测试

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L32: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L42: - **CodeAgent Architecture** - LLM writes Python code in a persistent Jupyter-like namespace for browser automation
> L46: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 7 点)"
    x-axis ["2026-11-14", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 265 --> 435
    line [279, 280, 290, 334, 379, 405, 421]
```

2026-11-14 279 → 2026-12-13 421（+142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `9cc217bddf60` · [字段定义](../../DATASET.md)*
