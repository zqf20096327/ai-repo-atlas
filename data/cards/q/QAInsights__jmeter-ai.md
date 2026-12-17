# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-17 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 组织维护

**Apache JMeter 的 AI 插件：用自然语言构建和编辑压测计划**

以 JMeter 插件形式分发的 AI 助手，面向使用 JMeter 做负载测试的工程师。提供多模型聊天、Agent Mode（23 个工具自主编辑测试计划）、JSR223 脚本 AI 重构、从响应中生成提取器、参数化、Workload Designer 等功能；部分功能（Extract this、Parameterize this、Workload Designer）无需 API key 即可工作。通过 Plugins Manager 或手动放置 JAR 安装，要求 JMeter 5.6.3+ 与 Java 17+。内置免费聊天通道（限额）与匿名遥测，可关闭。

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

- Agent Mode 通过 23 个工具自主编辑测试计划
- 支持 API 与 CLI（Claude Code/Codex/OpenCode）两类提供方接入
- Extract this/Parameterize this 等功能无需 API key
- 在 JMeter 内直接运行 AI CLI 终端

## 适用场景

- 用一段提示词生成含断言和报告的负载测试计划
- 让 AI 修复失败的测试计划并用真实 JMeter 运行验证
- 在 JMeter 图形界面内调用 AI 重构 JSR223 脚本
- 把生成的测试计划放入 CI 无头运行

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
    x-axis ["2026-11-18", "2026-11-20", "2026-12-16", "2026-12-17"]
    y-axis "stars" 65 --> 68
    line [66, 67, 66, 66]
```

2026-11-18 66 → 2026-12-17 66（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `746a5b4fa8aa` · [字段定义](../../DATASET.md)*
