# astack-tech/astack

⭐ 61 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/astack-tech/astack) · [官网](https://astack.tech) · 个人维护 · 中文 README

**TypeScript 组件化框架：构建 AI 应用与 Agent**

AStack 是面向 AI 应用的 TypeScript 框架，核心规则是一切皆组件：模型、工具、Agent 与自定义逻辑均为带输入输出端口的组件，Pipeline 将端口连接成图，数据沿连接流动。运行时为基于 RxJS 的 HLang 流式编程运行时，每条连接是一个 observable 流。组件可独立调用 run(input) 或加入管道，Agent、多步工作流与路由由这些原语构成。安装需 Node.js 20+，按 npm 包拆分为 core/components/tools/integrations，当前处于 public beta，API 可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 组件+端口+Pipeline 的类型化响应式数据流模型
- Agent 仅依赖 chatCompletion 接口，兼容任意 OpenAI 协议 API
- 提供 Agent、StreamingAgent、RLMAgent、TextSplitter、ToolInvoker 等组件
- 12 个单文件示例覆盖组件、路由、工具调用到流式 Agent

## 适用场景

- 用 TypeScript 搭建基于组件图结构的 AI 应用
- 接入 OpenAI 兼容 API（含本地 Ollama/vLLM）构建 Agent
- 构建多步工作流如大纲-草稿-编辑链路
- 通过 SSE 将流式 Agent 提供为 HTTP 服务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: AStack is a TypeScript framework for AI applications. It has one rule: **everything is a component**. Models, tools
> L72: An agent depends on one interface, `chatCompletion(messages)`, not on a vendor. `OpenAICompatible` calls any API th

## 星数曲线

```mermaid
xychart-beta
    title "astack-tech/astack 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 34 --> 64
    line [36, 38, 44, 45, 47, 49, 50, 51, 52, 53, 55, 58, 59, 60, 61, 62, 61, 61]
```

2026-12-03 36 → 2027-01-01 61（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `60660a526437` · [字段定义](../../DATASET.md)*
