# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-19 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 组织维护

**为 JMeter 用户提供 AI 构建/修复压测脚本的插件**

Apache JMeter 的 AI 插件，通过对话与 Agent Mode 构建、调试和修复测试计划：Agent 经 26 个工具自主编辑测试计划，@this/@fix/@optimize 等上下文命令按测试计划定制；离线功能（Extract this、Parameterize this、Workload Designer）无需 API key。支持多模型聊天、流式输出、OpenAPI/HAR 导入、Grafana/GitHub/Slack/Jira/MCP 连接器、会话持久化与上下文/成本统计。运行依赖 Apache JMeter 5.6.3+ 与 Java 17+；无自有 provider 时仅可用受限的免费聊天通道。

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

- Agent Mode 通过 26 个工具自主编辑 JMeter 测试计划
- 多 provider 聊天：Claude/OpenAI/Gemini/DeepSeek/Ollama/OpenRouter/AWS Bedrock 等
- Extract this 离线生成并实测校验提取器，无需 API key
- OpenAPI 3/Swagger 2/HAR 导入自动生成 HTTP Request 采样器

## 适用场景

- 从一段自然语言描述生成带断言和报告的 JMeter 压测计划
- 让 Agent 自动修复运行失败的测试计划（Make it pass）
- 把硬编码参数批量转成 CSV 变量做参数化
- 在 JSR223 编辑器中用 AI 重构和格式化脚本

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L41: |🤖 **Multi-Model Chat**|Talk to API-backed Claude, OpenAI, Google Gemini, DeepSeek, Ollama, Grok (xAI), OpenRouter,
> L51: |🤖 **Agent Mode**|AI autonomously edits your test plan through 26 tools with API-backed Claude, OpenAI, Gemini, Dee
> L71: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-16", "2026-12-20"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-11-21 67 → 2026-12-20 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e26f77a0e583` · [字段定义](../../DATASET.md)*
