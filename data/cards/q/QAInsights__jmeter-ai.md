# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 个人维护

**Apache JMeter 的 AI 插件：对话式构建与修复测试计划**

以 JMeter 插件形式提供，内嵌 Agent 面板：通过聊天或 Agent 模式（26 个工具）自动生成与编辑测试计划，支持流式输出、@this/@fix/@lint 等上下文命令、Make it pass 自动修复并用真实 JMeter 运行验证、OpenAPI/HAR 导入生成采样器，以及免 API key 的响应值提取和参数化。免费档每月 25 条聊天消息；CLI 后端可调 Claude Code/Codex/OpenCode，另内置 AI 终端与 MCP 连接器（Grafana/GitHub/Slack/Jira）。需 JMeter 5.6.3+ 与 Java 17+。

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

- Agent 模式经 26 个工具自主编辑测试计划
- Extract this / Parameterize this 免 API key 本地构建提取器与 CSV 变量
- Make it pass：受限 Agent 修复失败并以真实 JMeter 运行验证
- 内置 AI CLI 终端可运行 Claude Code/Codex/OpenCode

## 适用场景

- 用自然语言生成多用户购物流程等压测计划
- 导入 OpenAPI 规范或 HAR 录制生成 HTTP 采样器
- 让 Agent 自动修复失败的单用户冒烟测试
- 在 CI 中以 Docker 镜像无头运行生成的测试计划

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Build, Debug, and Fix JMeter Tests with AI.**
> L49: |🤖 **Multi-Model Chat**|Talk to API-backed Claude, OpenAI, Google Gemini, DeepSeek, Ollama, Grok (xAI), OpenRouter,
> L59: |🤖 **Agent Mode**|AI autonomously edits your test plan through 26 tools with API-backed Claude, OpenAI, Gemini, Dee

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-16", "2026-12-23"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-11-24 67 → 2026-12-23 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `e981a8c6f1ca` · [字段定义](../../DATASET.md)*
