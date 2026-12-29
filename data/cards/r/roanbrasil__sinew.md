# roanbrasil/sinew

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/roanbrasil/sinew) · 个人维护

**Rust 版 LLM chains、agent 图与追踪的统一类型化工作区**

面向 Rust 开发者的 LLM 基础设施工作区，将 chains、检索（RAG）、agent 图、长期记忆、检查点、MCP/A2A 协议适配、HTTP 部署服务、追踪与评测组织为约 18 个 crate，分别对应 LangChain/LangGraph/LangSmith 各组件的角色。核心机制：类型化状态图（编译期报告问题）、LCEL 式 Runnable 管道、可持久化工具调用、离线优先测试（录制回放）。限制：版本 0.1，Postgres 后端与 Cedar 需单独 feature，Python 绑定等仍在路线图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 约 18 个 crate 覆盖 chains、RAG、图、追踪、评测、部署全链路
- 类型化状态图：compile() 一次性报告所有图问题
- 支持 MCP 与 A2A 协议的客户端与服务端适配
- no unsafe、离线优先：录制回放与 scripted model 测试

## 适用场景

- 用 Rust 构建 LLM agent 与多智能体工作流
- 为 agent 系统搭建自托管追踪与监控界面
- 通过 MCP/A2A 将模型或图暴露为可调用服务
- 对 RAG 检索链做数据集与评测实验

## 场景标签

`Agent 框架` `RAG` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L11: LLM chains, agent graphs, retrieval, tracing, evaluation and deployment in Rust: the
> L22: |`sinew-harness`|Deep agents / Claude-Code-style harness|`Agent` with file, shell, HTTP and todo tools, subagents, 
> L25: |`sinew-serve`|LangGraph Platform / LangServe|HTTP server for graphs and agents: assistants, threads, runs (wait, S

## 星数曲线

```mermaid
xychart-beta
    title "roanbrasil/sinew 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-29 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e86731d42052` · [字段定义](../../DATASET.md)*
