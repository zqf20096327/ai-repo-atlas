# openclaw/Tachikoma

⭐ 304 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/openclaw/Tachikoma) · [官网](http://tachikoma.build) · 组织维护

**Swift 开发者的统一 AI 模型接入 SDK**

Tachikoma 是一个 Swift 软件包，提供文本生成与流式输出、视觉与工具调用、实时语音与 agent 工作流能力，覆盖托管与本地 AI 服务商。面向需要单一类型安全、并发安全接口的 Swift 应用，替代为每家服务商单独写客户端。内置模型目录涵盖多家服务商，并支持自定义 OpenAI 兼容与 Anthropic 兼容端点；凭据可从环境变量或 TKAuthManager 配置读取；包按 Core/Agent/Audio/MCP 模块拆分，按需链接。要求 Swift 6.2，声明 Apple 各平台部署目标，Linux 由 CI 覆盖。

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

- 统一类型安全接口生成与流式输出，覆盖托管与本地服务商
- 类型化工具调用，支持 maxSteps 多步执行
- 支持自定义 OpenAI 兼容与 Anthropic 兼容端点
- 模块化产品：Core/Agent/Audio/MCP 按需链接

## 适用场景

- 在 Swift 应用中通过一个 SDK 接入多家模型服务商
- 构建带工具调用的 agent 工作流
- 集成转录、语音合成与实时语音功能
- 通过 LM Studio 或 Ollama 使用本地模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: Tachikoma is a Swift package for generating and streaming text, using vision and tools, and building realtime voice
> L65: The built-in catalog covers OpenAI, Anthropic, Google Gemini, xAI, MiniMax, Kimi, Mistral, Groq, Ollama, and LM Stu

## 星数曲线

```mermaid
xychart-beta
    title "openclaw/Tachikoma 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 301 --> 305
    line [303, 302, 303, 304, 304]
```

2026-11-30 303 → 2026-12-29 304（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a1d51b5181b2` · [字段定义](../../DATASET.md)*
