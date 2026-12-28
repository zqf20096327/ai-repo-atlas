# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-27 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 组织维护

**Apache JMeter 的 AI 插件：用对话构建和修复压测计划**

以 JMeter 插件形式嵌入负载测试工作流：Agent 模式通过 26 个工具自主编辑测试计划，支持从单条提示生成多用户压测场景；对话模式可接入多家 API 提供商或 CLI 账号。非 AI 功能包括离线参数化、响应提取器生成（无需 API key）、Workload Designer 与 Chaos Mesh 混沌测试。要求 JMeter 5.6.3+ 与 Java 17+，通过一键安装脚本、Plugins Manager 或手动放置 JAR 安装；免费层每月 25 条消息，经 jmeter.ai 转发至 DeepInfra 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 模式通过 26 个工具自主编辑 JMeter 测试计划
- 支持 API 与 CLI（Claude Code/Codex/OpenCode）两类模型接入
- Extract this / Parameterize this 离线功能无需 API key
- 提供 headless daemon 的 REST/SSE/MCP 服务用于 IDE 集成

## 适用场景

- 用自然语言生成并调试 JMeter 压测计划
- 从 OpenAPI/Swagger 描述或 HAR 录制自动生成 HTTP 采样器
- 让 AI 修复跑失败的测试计划并逐轮验证
- 在压测期间用 Chaos Mesh 做混沌测试并让 AI 解释结果

## 场景标签

 · 领域:软件测试/性能测试

## 证据(README 行号)

> L49: |🤖 **Multi-Model Chat**|Talk to API-backed Claude, OpenAI, Google Gemini, DeepSeek, Ollama, Grok (xAI), OpenRouter,
> L61: |🤖 **Agent Mode**|AI autonomously edits your test plan through 26 tools with API-backed Claude, OpenAI, Gemini, Dee
> L80: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-16", "2026-12-28"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-11-29 67 → 2026-12-28 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `28f6867381a8` · [字段定义](../../DATASET.md)*
