# openclaw/Tachikoma

⭐ 302 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/openclaw/Tachikoma) · [官网](http://tachikoma.build) · 组织维护

**Swift 开发者的统一 AI 模型接入 SDK**

Tachikoma 是一个 Swift 包，为托管与本地 AI 提供商提供类型化、并发安全的统一接口，支持文本生成与流式输出、视觉、工具调用以及实时语音和 agent 工作流。内置 OpenAI、Anthropic、Gemini 等提供商目录，也接受自定义 OpenAI/Anthropic 兼容端点。包按 Core、Agent、Audio、MCP 分为可选模块，按需链接。要求 Swift 6.2，通过 Swift Package Manager 安装，Apple 各平台有部署目标，Linux 由 CI 覆盖。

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

- 一个类型化并发安全接口覆盖多个托管与本地提供商
- 工具调用执行并回喂结果，支持 maxSteps 多步循环
- 可选模块：Agent 会话、音频转写/合成、MCP 集成
- 支持自定义 OpenAI 兼容与 Anthropic 兼容端点

## 适用场景

- 在 Swift 应用中接入多家模型提供商而不写各自客户端
- 构建带工具调用的 agent 工作流
- 开发实时语音或转写功能
- 通过 LM Studio/Ollama 使用本地模型

## 场景标签

 · 领域:AI 应用开发基础设施

## 证据(README 行号)

> L13: Tachikoma is a Swift package for generating and streaming text, using vision and tools, and building realtime voice
> L65: The built-in catalog covers OpenAI, Anthropic, Google Gemini, xAI, MiniMax, Kimi, Mistral, Groq, Ollama, and LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Tachikoma 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-23"]
    y-axis "stars" 301 --> 304
    line [303, 302, 302]
```

2026-11-24 303 → 2026-12-23 302（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ff413a51fd93` · [字段定义](../../DATASET.md)*
