# QAInsights/jmeter-ai

⭐ 67 · Java · MIT · 推送 2026-12-06 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 组织维护

**JMeter 插件：用 AI 生成和编辑压测测试计划**

Feather Wand 是 Apache JMeter 的 AI 插件（jar 形式），提供聊天界面、Agent Mode（23 个工具自主编辑测试计划）、从单条提示生成负载测试、右键生成提取器/CSV 参数化、JSR223 脚本 AI 重构、Workload Designer 等功能。支持接入 Claude、OpenAI、Gemini、DeepSeek、Ollama、Bedrock 等 API 提供商，以及 Claude Code/Codex 等 CLI 账号；内置限量的 Feather Wand Free（经 jmeter.ai 转发至 DeepInfra）。需 JMeter 5.6.3+ 与 Java 17+，经 Plugins Manager 或手动放 jar 安装。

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

- Agent Mode 通过 23 个工具自主编辑测试计划，可用真实 JMeter 运行验证修复
- 右键 Extract this / Parameterize this 在无 API key 时可用
- 多模型聊天与流式输出，支持对话持久化与导出 Markdown/HTML
- AI CLI Terminal 在 JMeter 内运行 Claude Code、Codex、OpenCode 等命令行

## 适用场景

- 用一句提示生成含断言和报告的 JMeter 负载测试
- 让 AI 修复失败测试并逐轮用真实运行验证
- 把硬编码参数批量转成 CSV 变量或响应提取器
- 在压测工作流中切换多家模型提供商

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **AI-powered assistant for Apache JMeter**
> L44: |🤖 **Agent Mode**|AI autonomously edits your test plan through 23 tools with API-backed Claude, OpenAI, Gemini, Dee
> L56: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-20", "2026-12-07"]
    y-axis "stars" 64 --> 68
    line [65, 66, 67, 67]
```

2026-11-07 65 → 2026-12-07 67（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `e4f9cbe77b84` · [字段定义](../../DATASET.md)*
