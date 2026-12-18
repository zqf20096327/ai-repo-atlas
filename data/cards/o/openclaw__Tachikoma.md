# openclaw/Tachikoma

⭐ 302 · Swift · MIT · 推送 2026-12-12 · [GitHub](https://github.com/openclaw/Tachikoma) · [官网](http://tachikoma.build) · 组织维护

**Swift SDK：用一套类型安全接口接入多家托管与本地 AI 模型**

面向 Swift 应用的 AI 提供方接入包，提供生成与流式文本、视觉、工具调用及实时语音/agent 工作流能力。通过 Swift Package Manager 安装，要求 Swift 6.2，声明 macOS 14、iOS 17 等部署目标。内置 OpenAI、Anthropic、Gemini、xAI、Ollama、LM Studio 等模型目录，支持自定义 OpenAI/Anthropic 兼容端点，按 Core/Agent/Audio/MCP 拆分可选模块，凭据可从环境变量或 TKAuthManager 读取。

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

- provider-neutral 的统一 Swift 接口，支持生成、流式、视觉与工具调用
- 内置多家托管与本地提供方目录，并接受 OpenAI/Anthropic 兼容自定义端点
- 模块化产品：Core、Agent、Audio（转录/语音/实时）、MCP 集成
- 凭据支持环境变量与 TKAuthManager 存储档案两种方式

## 适用场景

- 为 Swift 应用接入多家模型而不写各提供方专属客户端
- 构建带工具调用的 agent 对话流程
- 在应用中接入转录与实时语音能力
- 通过 Ollama/LM Studio 使用本地模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Tachikoma is a Swift package for generating and streaming text, using vision and tools, and building realtime voice
> L65: The built-in catalog covers OpenAI, Anthropic, Google Gemini, xAI, MiniMax, Kimi, Mistral, Groq, Ollama, and LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Tachikoma 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-12-09", "2026-12-18"]
    y-axis "stars" 301 --> 304
    line [303, 302, 302]
```

2026-11-19 303 → 2026-12-18 302（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `85fb33f4bdd2` · [字段定义](../../DATASET.md)*
