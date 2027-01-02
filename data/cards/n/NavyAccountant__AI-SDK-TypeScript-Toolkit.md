# NavyAccountant/AI-SDK-TypeScript-Toolkit

⭐ 72 · 推送 2026-12-22 · [GitHub](https://github.com/NavyAccountant/AI-SDK-TypeScript-Toolkit) · 组织维护

**面向 TypeScript 开发者的多供应商 AI 应用与 Agent 构建工具包**

provider-agnostic 的 TypeScript 工具包，提供统一 API 调用 OpenAI、Anthropic、Google 等供应商模型，默认经 Vercel AI Gateway 选模型，也可安装各供应商包直连。核心能力包括 generateText 文本生成、基于 zod schema 的结构化输出、组合模型+指令+工具的 ToolLoopAgent，以及面向 Next.js/React/Svelte/Vue 的聊天与生成式界面 hooks。需要 Node.js 22+；另为 Claude Code、Cursor 等编码 agent 提供 skill 安装。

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

- 统一 provider 架构：AI Gateway 字符串选模型或直连供应商包
- generateText 与 zod schema 结构化输出
- ToolLoopAgent 组合模型、系统指令与工具
- AI SDK UI 提供 React/Svelte/Vue/Next.js 聊天与生成式界面 hooks

## 适用场景

- 用 TypeScript 构建 LLM 聊天应用
- 开发带工具调用的 AI agent
- 在多个模型供应商之间用统一 API 切换
- 生成符合 schema 的结构化数据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: AI SDK is a free, open-source, provider-agnostic TypeScript toolkit for developers building AI-powered applications 
> L31: The SDK offers a unified API for providers including OpenAI, Anthropic, and Google. By default, model strings use t
> L77: 🩷 **ToolLoopAgent** combines a model, system instructions, and tools. The SDK's source examples include a local-she

## 星数曲线

```mermaid
xychart-beta
    title "NavyAccountant/AI-SDK-TypeScript-Toolkit 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 66 --> 146
    line [116, 140, 76, 74, 72, 72]
```

2026-12-10 116 → 2027-01-02 72（-44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `51b5ee123efc` · [字段定义](../../DATASET.md)*
