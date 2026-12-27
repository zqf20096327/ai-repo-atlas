# QAInsights/jmeter-ai

⭐ 66 · Java · MIT · 推送 2026-12-26 · [GitHub](https://github.com/QAInsights/jmeter-ai) · [官网](https://jmeter.ai) · 组织维护

**给 Apache JMeter 用的 AI 插件：对话式构建与修复压测计划**

以 JMeter 插件形式提供的 AI agent：在 JMeter 内通过聊天或 Agent Mode（26 个工具）自动构建、审查、修复压测计划，支持接入 Claude/OpenAI/Gemini/DeepSeek/Ollama 等 API 或 CLI 管理的 ChatGPT/Codex、Claude Code 账号。另有无 API key 的离线功能：响应值提取、参数化为 CSV 变量、Workload Designer 生成 CLI 命令；并通过 token 认证的 loopback REST/SSE/MCP 提供 headless 模式供 IDE 集成。依赖 JMeter 5.6.3+ 与 Java 17+。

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

- Agent Mode 通过 26 个工具自主编辑测试计划
- Extract this：用 JMeter 自身 extractor 代码验证候选提取器，无需 API key
- 内置 AI CLI 终端可运行 Claude Code、Codex、OpenCode 等
- Headless daemon 提供回环 REST/SSE/Streamable MCP 服务

## 适用场景

- 用自然语言生成多用户购物流程等压测计划
- Make it pass：单用户试跑后由受限 agent 修复失败断言
- 在 JMeter 内直接调用 Claude Code/Codex 等 CLI 工具
- 通过 OpenAPI/Swagger/HAR 导入自动添加 HTTP 采样器

## 场景标签

 · 领域:软件测试/负载测试

## 证据(README 行号)

> L5: **Build, Debug, and Fix JMeter Tests with AI.**
> L49: |🤖 **Multi-Model Chat**|Talk to API-backed Claude, OpenAI, Google Gemini, DeepSeek, Ollama, Grok (xAI), OpenRouter,
> L79: **Requirements:** Apache JMeter 5.6.3+ running on Java 17 or newer. Feather Wand is compiled for Java 17 (class ver

## 星数曲线

```mermaid
xychart-beta
    title "QAInsights/jmeter-ai 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-16", "2026-12-27"]
    y-axis "stars" 65 --> 68
    line [67, 66, 66]
```

2026-11-28 67 → 2026-12-27 66（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `29d77f9676f5` · [字段定义](../../DATASET.md)*
