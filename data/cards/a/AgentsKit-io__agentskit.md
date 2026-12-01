# AgentsKit-io/agentskit

⭐ 42 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/AgentsKit-io/agentskit) · [官网](https://www.agentskit.io/) · 个人维护

**给 JavaScript 开发者的模块化 AI agent 构建工具包**

由 24 个包组成的 JavaScript agent 构建工具集：核心包零运行时依赖并有 10 KB gzip 预算约束，通过六个 ADR 合同（adapter/tool/memory/retriever/skill/runtime）保证各组件可替换。提供自主 agent 运行时（ReAct 循环、委托）、工具注册、记忆后端、RAG 检索、React/Ink 等多框架 UI 绑定、评测与可观测性扩展，以及可暴露为 MCP 服务器的工具层。核心包为 stable（v1.12.8），其余包均为 beta 独立演进；面向 Python 场景不适用。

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

- 六个版本化 ADR 合同约束 adapter、tool、memory、retriever、skill、runtime 可替换
- 24 个包按需组合：runtime/tools/memory/rag/UI 绑定/observability/eval/mcp 等
- 适配器一行切换 provider，含本地 Ollama 无 key 运行路径
- 面向 AI agent 的文档接口：完整公开 API 声称在 2000 token 内

## 适用场景

- 在 React/Vue/终端等多端构建流式对话与工具调用
- 搭建无 UI 的自主 agent（ReAct、工具、技能、多 agent 委托）
- 对自有文档做 RAG 检索与重排
- 通过 MCP 把自有工具接入 Claude Desktop / Cursor

## 场景标签

`Agent 框架` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L67: |**AgentsKit**|**This repo**|The agent building blocks: adapters, runtime, tools, memory, RAG, UI, evals, observabi
> L137: |**Agent runtime**|First-class (ReAct, tools, skills, delegation, memory, RAG)|None|Yes, but heavy|None|
> L163: |`@agentskit/runtime`|Autonomous agent runtime (ReAct loop, delegation)|beta|

## 星数曲线

```mermaid
xychart-beta
    title "AgentsKit-io/agentskit 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-23", "2026-12-01"]
    y-axis "stars" 36 --> 43
    line [37, 38, 37, 39, 40, 41, 42, 42]
```

2026-10-29 37 → 2026-12-01 42（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `0cb650be873a` · [字段定义](../../DATASET.md)*
