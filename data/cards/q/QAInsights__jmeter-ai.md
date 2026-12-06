# QAInsights/jmeter-ai

⭐ 67 · Java · MIT · 推送 2026-12-05 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 个人维护

**Apache JMeter 的 AI 插件：对话与 Agent 生成/编辑压测计划**

Feather Wand 是一个 Apache JMeter 插件（要求 JMeter 5.6.3+ 与 Java 17+），为 JMeter 增加多模型聊天、Agent Mode（通过 23 个工具自主编辑测试计划）、AI CLI 终端、上下文命令（@lint/@fix/@optimize 等）等功能。部分功能（Extract this、Parameterize this、Workload Designer）无需 API key 即可运行；内置 Feather Wand Free 免费通道有消息配额限制且不支持 Agent Mode。通过 Plugins Manager 或手动放置 JAR 安装，设置存入 JMeter 的 user.properties。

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

- Agent Mode 通过 23 个工具自主编辑测试计划
- 支持 API 与 CLI 两类模型接入（Claude Code/Codex/OpenCode 终端内置）
- Extract this / Parameterize this / Workload Designer 无需 API key
- Make it pass：以真实 JMeter 运行验证并修复失败计划

## 适用场景

- 用一句话生成带断言和报告的 JMeter 压测计划
- 对现有测试计划做 AI 审查、重构与修复
- 将硬编码值批量参数化为 CSV 变量
- 在 JMeter 内直接使用 Claude Code/Codex 等 CLI

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: **AI-powered assistant for Apache JMeter**
> L44: |🤖 **Agent Mode**|AI autonomously edits your test plan through 23 tools with API-backed Claude, OpenAI, Gemini, Dee
> L56: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-20", "2026-12-06"]
    y-axis "stars" 64 --> 68
    line [65, 66, 67, 67]
```

2026-11-06 65 → 2026-12-06 67（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `6d1cb4af440d` · [字段定义](../../DATASET.md)*
