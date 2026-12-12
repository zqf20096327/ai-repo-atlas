# PatrolNinjaVelocity/AI-SDK-App-Toolkit

⭐ 116 · 推送 2026-12-09 · [GitHub](https://github.com/PatrolNinjaVelocity/AI-SDK-App-Toolkit) · 组织维护

**TypeScript 开发者构建 AI 应用与 agent 的统一 SDK**

面向 TypeScript 开发者的开源 AI 工具包，通过 provider 无关的统一 API 接入 OpenAI、Anthropic、Google 等模型供应商，支持网关字符串或直连两种模型选择方式。提供文本与结构化生成（基于 zod schema）、ToolLoopAgent 工具循环 agent，以及 AI SDK UI 的聊天与生成式界面 hooks，文档覆盖 Next.js、React、Svelte、Vue。要求 Node.js 22+；README 含下载压缩包与密码字样，需自行核实来源可靠性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 API 接入 OpenAI/Anthropic/Google，支持 Vercel AI Gateway 或供应商包直连
- generateText 支持 zod schema 的结构化输出
- ToolLoopAgent 配置模型、指令与工具的 agent 抽象
- AI SDK UI 提供聊天与生成式界面 hooks（React/Svelte/Vue/Next.js）

## 适用场景

- 在 Next.js/React 应用中接入多供应商 LLM
- 构建带工具调用的 agent
- 开发聊天机器人与生成式 UI

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: AI SDK is a free, open-source TypeScript toolkit for developers building AI-powered applications and agents. Its pro
> L31: 🩵 **One unified API** lets you work with providers such as OpenAI, Anthropic, and Google. The default Vercel AI Gat
> L83: AI SDK UI provides hooks for chatbots and generative interfaces, with documented use in Next.js, React, Svelte, and

## 星数曲线

```mermaid
xychart-beta
    title "PatrolNinjaVelocity/AI-SDK-App-Toolkit 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 115 --> 117
    line [116, 116]
```

2026-12-10 116 → 2026-12-12 116（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4a8b894fceb3` · [字段定义](../../DATASET.md)*
