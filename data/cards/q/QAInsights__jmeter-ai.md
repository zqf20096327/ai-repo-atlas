# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-24 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 个人维护

**Apache JMeter 的 AI 插件：用对话构建与修复压测计划**

Feather Wand 是嵌入 JMeter 的 AI 插件，通过多模型聊天与 Agent Mode（26 个工具）自动编辑测试计划；支持 OpenAPI/HAR 导入、上下文命令（@fix/@optimize 等）、Make-it-pass 自修复循环与 Workload Designer。部分功能（Extract this、Parameterize、Workload Designer）无需 API key 即可离线使用；免费层每月 25 条聊天消息经 jmeter.ai 转发至 DeepInfra 托管模型。安装方式包括一键脚本、Plugins Manager 或手动放置 JAR，要求 JMeter 5.6.3+ 与 Java 17+。提供无头 daemon（REST/SSE/MCP）供 IDE 集成。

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

- Agent Mode 通过 26 个工具自主编辑测试计划
- Extract this/Parameterize 无需 API key，用 JMeter 自身代码验证提取结果
- 内置 AI CLI 终端运行 Claude Code/Codex/OpenCode 等
- 无头 daemon 提供回环 REST/SSE/Streamable MCP 服务

## 适用场景

- 用自然语言提示生成多用户压测场景
- 让 Agent 自动修复失败的测试计划并在真实运行中验证
- 在 JMeter 内直接调用 AI CLI 工具重构 JSR223 脚本

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Build, Debug, and Fix JMeter Tests with AI.**
> L52: |🎯 **Extract this**|Highlight a value in a View Results Tree response, right-click and pick **Extract this (Feather
> L59: |🤖 **Agent Mode**|AI autonomously edits your test plan through 26 tools with API-backed Claude, OpenAI, Gemini, Dee

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-25"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-11-26 67 → 2026-12-25 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `0be6c32416f1` · [字段定义](../../DATASET.md)*
