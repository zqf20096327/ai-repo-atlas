# QAInsights/jmeter-ai

⭐ 67 · Java · MIT · 推送 2027-01-01 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 个人维护

**Apache JMeter 的 AI 插件：用对话构建和修复测试计划**

以 JMeter 插件形式提供的 AI 代理，嵌入在 JMeter 界面内：通过多模型聊天与 Agent Mode 自动编辑测试计划，支持 27 个工具调用、上下文相关命令（@fix/@lint/@optimize 等）、OpenAPI/HAR 导入、响应值提取与参数化（后两项离线免 API key）。提供 Headless 守护进程以 REST/SSE/MCP 供 IDE 集成，支持 Chaos Mesh 故障注入与 Grafana/GitHub/Slack/Jira 连接器。需 JMeter 5.6.3+ 与 Java 17+，经安装脚本或 Plugins Manager 安装。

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

- Agent Mode 通过 27 个工具自主编辑测试计划
- Extract this / Parameterize this 离线工作，无需 API key
- Headless 守护进程提供 REST、SSE 与 Streamable MCP 服务
- 多模型聊天接入 Claude、OpenAI、Gemini、DeepSeek、Ollama 等

## 适用场景

- 用一段提示生成多用户购物流程的 JMeter 压测计划
- 让 AI 代理修复失败的单用户冒烟测试并逐轮验证
- 在压测同时用 Chaos Mesh 破坏应用并检验 SLA

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Build, Debug, and Fix JMeter Tests with AI.**
> L58: |🤖 **Multi-Model Chat**|Talk to API-backed Claude, OpenAI, Google Gemini, DeepSeek, Ollama, Grok (xAI), OpenRouter,
> L90: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-16", "2027-01-02"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-12-04 67 → 2027-01-02 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `12369cff5a7b` · [字段定义](../../DATASET.md)*
