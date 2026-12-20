# billy-enrizky/openbrowser-ai

⭐ 456 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/billy-enrizky/openbrowser-ai) · [官网](https://docs.openbrowser.me/) · 个人维护

**让 LLM 写 Python 代码自主操控浏览器完成自动化任务**

基于 Chrome DevTools Protocol 直连与 CodeAgent 架构的浏览器自动化框架：LLM 在持久命名空间中生成并执行 Python 代码，完成网页导航、交互与信息抽取。支持 15 家 LLM 提供商、截图视觉理解、CAPTCHA 检测与人机交接（本地 Whisper 音频转写、可选 2Captcha/CapSolver）、批量抓取、会话录制回放与视频录制，并提供 MCP Server 供 Claude Desktop、Claude Code 等 AI 助手调用。以 Python 包与 CLI 形式分发，需 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CodeAgent 架构：LLM 生成的 Python 代码在持久命名空间中执行
- 直连 CDP 协议控制浏览器，支持无浏览器（HTTP）抓取模式
- CAPTCHA 本地检测分类与可选音频解题（本地 Whisper 或远程转写后端）
- MCP Server 接入 Claude Desktop/Claude Code/Codex 等 AI 助手，附 8 个引导技能

## 适用场景

- 自动抓取电商商品页面数据
- 自动填写网页表单或预订流程
- 把浏览器操作作为 MCP 工具接入桌面 AI 助手
- 对网页端到端流程做自动化测试

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L38: OpenBrowser is a framework for intelligent browser automation. The framework combines direct CDP communication with
> L52: - **15 LLM Providers** - OpenAI, Anthropic, Google, Groq, AWS Bedrock, Azure, Ollama, DeepSeek, Cerebras, OpenRoute
> L53: - **MCP Server** - Model Context Protocol for Claude Desktop, Claude Code, Codex, OpenCode, and other AI assistants

## 星数曲线

```mermaid
xychart-beta
    title "billy-enrizky/openbrowser-ai 星数(近 13 点)"
    x-axis ["2026-11-21", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 262 --> 473
    line [279, 280, 290, 334, 379, 405, 421, 437, 448, 450, 453, 455, 456]
```

2026-11-21 279 → 2026-12-20 456（+177）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `507757ac0453` · [字段定义](../../DATASET.md)*
