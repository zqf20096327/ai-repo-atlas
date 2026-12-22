# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-21 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 个人维护

**Apache JMeter 的 AI 插件：用 AI 构建和修复测试计划**

Feather Wand 是嵌入 JMeter 的 AI 插件，提供多模型聊天、Agent Mode（26 个工具自主编辑测试计划）、上下文命令（@fix/@optimize 等）、响应值提取与参数化（离线可用）、Workload Designer、API spec/HAR 导入及 Grafana/GitHub/Slack 连接器。面向使用 JMeter 做压测的测试工程师与开发者。安装需 JMeter 5.6.3+ 和 Java 17+；无 API key 时提供每月 25 条免费消息。运行测试计划本体仍由 JMeter 执行。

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

- Agent Mode 通过 26 个工具自主构建和修改 JMeter 测试计划
- 支持 API 后端（Claude/OpenAI/Gemini/DeepSeek/Ollama 等）与 CLI 管理（Claude Code/Codex/OpenCode）两类接入
- Extract this / Parameterize this 离线工作流无需 API key
- Make it pass：受限 Agent 修复失败并用真实 JMeter 运行验证

## 适用场景

- 从一句 prompt 生成带断言和报告的 JMeter 压测计划
- 高亮响应值自动生成 JMeter 提取器并参数化请求
- 接入 API spec 或 HAR 录制自动生成 HTTP sampler
- Agent 自动修复失败测试计划并在 CI 中无头运行

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **Build, Debug, and Fix JMeter Tests with AI.**
> L43: |🤖 **Multi-Model Chat**|Talk to API-backed Claude, OpenAI, Google Gemini, DeepSeek, Ollama, Grok (xAI), OpenRouter,
> L71: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-22"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-11-23 67 → 2026-12-22 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `33b529844024` · [字段定义](../../DATASET.md)*
