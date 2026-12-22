# NavyAccountant/AI-SDK-TypeScript-Toolkit

⭐ 140 · 推送 2026-12-09 · [GitHub](https://github.com/NavyAccountant/AI-SDK-TypeScript-Toolkit) · 组织维护

**面向开发者的 TypeScript AI 应用与 Agent 构建工具包**

Vercel 维护的 provider-agnostic TypeScript 工具包，提供统一 API 生成文本与结构化数据，构建应用与 Agent。机制上通过统一 provider 架构接入 OpenAI、Anthropic、Google 等，默认经 Vercel AI Gateway 选模型，也可安装 provider 包直连；ToolLoopAgent 组合模型、系统指令与工具；AI SDK UI 提供聊天与生成式界面 hooks，集成 Next.js、React、Svelte、Vue。需 Node.js 22+，npm 安装。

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

- 统一 provider 架构：同一 API 接入 OpenAI/Anthropic/Google，支持 Gateway 或直连
- generateText 文本生成与 Output.object + schema 结构化输出
- ToolLoopAgent 组合模型、指令与工具（含本地 shell 与图像生成工具示例）
- AI SDK UI hooks 支持 Next.js/React/Svelte/Vue 聊天与生成式界面

## 适用场景

- 用 TypeScript 构建聊天机器人与生成式 UI 应用
- 开发带工具调用循环的 AI Agent
- 在多 provider 之间统一切换模型接入

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3:  AI toolkit for TypeScript · Generate text and data · Build apps and agents
> L9: AI SDK is a free, open-source, provider-agnostic TypeScript toolkit for developers building AI-powered applications 
> L29: ## Unified provider architecture

## 星数曲线

```mermaid
xychart-beta
    title "NavyAccountant/AI-SDK-TypeScript-Toolkit 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-21", "2026-12-22"]
    y-axis "stars" 114 --> 142
    line [116, 140, 140]
```

2026-12-10 116 → 2026-12-22 140（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b9fc3d84e967` · [字段定义](../../DATASET.md)*
