# billy-enrizky/openbrowser-ai

⭐ 455 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**用 LLM 生成代码驱动 CDP 的浏览器自动化框架**

OpenBrowser 是一个浏览器自动化框架，结合 CDP 直连与 CodeAgent 架构：LLM 在持久命名空间中编写并执行 Python 代码，自主导航、操作网页并提取信息。提供 CLI 守护进程、批量抓取（含无浏览器 HTTP 模式）、会话录制回放、视频录制、MCP Server 以及 Claude Code 插件与 8 个技能包；支持 15 家 LLM 提供商与截图视觉理解；CAPTCHA 处理为可选模块，本地方案无需 API key，远程方案需 2Captcha/CapSolver 密钥。需 Python 3.12+。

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

- CodeAgent 架构：LLM 在持久 Jupyter 式命名空间中编写执行 Python 代码
- 原生 DDGS 网页搜索，内置相关性校验与多提供商回退
- MCP Server 支持 Claude Desktop、Claude Code、Codex、OpenCode 等客户端
- 工作流录制可导出为 Jupyter notebook 或 API 爬虫代码

## 适用场景

- 批量抓取商品页面并导出 markdown/json 结果
- 自动填写表单、预订流程等重复性网页操作
- 接入 Claude Code 做 AI 助手的浏览器执行层
- 录制浏览器会话并导出为可复用爬虫代码

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L52: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 262 --> 472
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 455]
```

2026-11-20 279 → 2026-12-19 455（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `058fd25e9bfe` · [字段定义](../../DATASET.md)*
