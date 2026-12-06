# openclaw/Tachikoma

⭐ 303 · Swift · MIT · 推送 2026-12-05 · [GitHub](https://github.com/openclaw/Tachikoma) · [官网](http://tachikoma.build) · 组织维护

**Swift 开发者的多 AI 提供商统一 SDK**

Tachikoma 是一个 Swift package，提供统一类型化、并发安全的接口，用于文本生成与流式输出、视觉与工具调用，以及实时语音和 agent 工作流，覆盖托管与本地 AI 提供商。内置目录覆盖 OpenAI、Anthropic、Google Gemini、xAI、MiniMax、Kimi、Mistral、Groq、Ollama、LM Studio，并支持自定义 OpenAI/Anthropic 兼容端点。按模块拆分核心、Agent、音频、MCP 集成，凭据可从环境变量或 TKAuthManager 读取。要求 Swift 6.2，支持 Apple 各平台与 Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个类型化、并发安全的接口统一多家提供商的文本生成与流式输出
- typed 工具调用，自动执行工具结果并回传最多 maxSteps 步
- 可选模块：Agent 会话、语音转录/TTS/实时音频、MCP 集成
- 支持自定义 OpenAI 兼容与 Anthropic 兼容端点

## 适用场景

- Swift 应用中用同一套代码接入多家模型提供商
- 在应用内构建带工具调用的 agent 工作流
- 通过 LM Studio/Ollama 调用本地模型
- 为 Swift 应用加入语音转录与实时音频功能

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Tachikoma is a Swift package for generating and streaming text, using vision and tools, and building realtime voice
> L65: The built-in catalog covers OpenAI, Anthropic, Google Gemini, xAI, MiniMax, Kimi, Mistral, Groq, Ollama, and LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Tachikoma 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-14", "2026-11-15", "2026-12-06"]
    y-axis "stars" 298 --> 304
    line [299, 301, 302, 303, 303]
```

2026-11-06 299 → 2026-12-06 303（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e5406bdfebf5` · [字段定义](../../DATASET.md)*
