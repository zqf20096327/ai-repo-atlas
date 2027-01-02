# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-31 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 个人维护

**JMeter 插件：用 AI 对话构建、修复压测测试计划**

Apache JMeter 的 AI 代理插件（Feather Wand）：在 JMeter 内通过对话生成与编辑测试计划，Agent Mode 经 27 个工具自主修改计划；支持接入 Claude、OpenAI、Gemini、DeepSeek、Ollama 等多家 API 或 CLI 型账号，提供提取器/参数化建议（离线可用）、@命令、OpenAPI/HAR 导入、Grafana/GitHub 等 MCP 连接器与无 UI 的 headless daemon。需 JMeter 5.6.3+ 与 Java 17+，经 Plugins Manager 或安装脚本装载；免费档每月 25 条消息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent Mode 以 27 个工具自主编辑测试计划，可经 Plan review 校验
- Extract this / Parameterize this 在本地运行且无需 API key
- 支持 OpenAPI 3 / Swagger 2 / HAR 导入生成 HTTP 采样器
- headless daemon 提供 REST/SSE/Streamable MCP 服务供 IDE 集成

## 适用场景

- 在 JMeter 里用自然语言生成多用户购物流程压测计划
- 让 AI 修复失败的单用户冒烟测试并逐轮验证
- 从浏览器 HAR 录制或 API 文档自动补齐请求采样器
- 在 CI 中以 headless 方式运行与集成测试计划

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Build, Debug, and Fix JMeter Tests with AI.**
> L70: |🤖 **Agent Mode**|AI autonomously edits your test plan through 27 tools with API-backed Claude, OpenAI, Gemini, Dee
> L74: |🧩 **Headless daemon**|Run Feather Wand without the Swing UI through a token-authenticated loopback REST, SSE and S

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `90efafb065ea` · [字段定义](../../DATASET.md)*
