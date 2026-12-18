# devoidfury/hotdog

⭐ 34 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/devoidfury/hotdog) · 个人维护

**面向本地开源模型的零依赖 AI agent 运行框架**

一个基于 Bun 的 agent harness，通过 TypeScript 源码直接运行，无任何 npm 依赖、无构建步骤。指向 llama.cpp/llama-swap/vllm 等 OpenAI 兼容端点，在本地硬件上跑完整 agent 栈。提供工具调用、扩展架构、Profile 组合、MCP 客户端、子代理与工作流图、JSONL 机器接口、工具调用审批门控，并以进程外执行器与 bwrap/seatbelt 沙箱执行工具命令。支持 one-shot CLI、交互式 CLI、Web UI 与 stdio RPC 四种模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零运行时依赖，依赖 Bun 从源码直接运行
- 支持 MCP 客户端（HTTP + stdio）与子代理/工作流图
- 工具调用审批门控与 bwrap/seatbelt 沙箱隔离
- one-shot/交互式 CLI/Web UI/JSONL RPC 四种运行模式

## 适用场景

- 在本地硬件上运行编码类 AI agent，不依赖云服务
- 通过扩展和 Profile 定制自己的 agent 行为与工具集
- 以 JSONL 机器接口将 agent 集成到其他程序

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **agent harness built for local, open-weight models.** Point it at llama.cpp, llama-swap, vllm, or any OpenAI-compat
> L78: - **Tool calling** -- File operations, bash, HTTP requests, web search, and more
> L84: - **Subagents and Workflow graphs** -- Delegate work to background task agents, workflows for long-horizon tasks wi

## 星数曲线

```mermaid
xychart-beta
    title "devoidfury/hotdog 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-18"]
    y-axis "stars" 23 --> 35
    line [24, 25, 26, 27, 28, 29, 32, 33, 34, 34]
```

2026-11-19 24 → 2026-12-18 34（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bfbc30da5f83` · [字段定义](../../DATASET.md)*
