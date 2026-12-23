# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-22 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 组织维护

**JMeter 的 AI 插件：用自然语言构建与修复压测计划**

作为 Apache JMeter 插件运行，提供聊天与 Agent 两种交互：通过 API 或 CLI 接入 Claude、OpenAI、Gemini、Ollama 等多个模型，Agent 模式用 26 个工具自主编辑测试计划；无 API key 的离线功能包括 Extract this（生成并验证提取器）、Parameterize this（CSV 参数化）与 Workload Designer。免费档每月 25 条聊天消息与一次引导 Agent 演示，经 jmeter.ai 转发至 DeepInfra 托管模型。要求 JMeter 5.6.3+ 与 Java 17。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 模式通过 26 个工具自主编辑 JMeter 测试计划
- Extract this / Parameterize this / Workload Designer 无需 API key
- 内置 AI CLI 终端运行 Claude Code、Codex、OpenCode 等
- 支持 OpenAPI/Swagger 与 HAR 导入生成 HTTP 采样器

## 适用场景

- 用一句提示词生成多用户购物流程的 JMeter 压测计划
- 让受限 Agent 自动修复跑失败的测试计划并逐轮验证
- 把测试计划放到 CI 的 Docker 镜像中无头运行

## 场景标签

 · 领域:软件测试/性能测试工具

## 证据(README 行号)

> L49: |🤖 **Multi-Model Chat**|Talk to API-backed Claude, OpenAI, Google Gemini, DeepSeek, Ollama, Grok (xAI), OpenRouter,
> L59: |🤖 **Agent Mode**|AI autonomously edits your test plan through 26 tools with API-backed Claude, OpenAI, Gemini, Dee
> L77: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `8c4925e835b7` · [字段定义](../../DATASET.md)*
