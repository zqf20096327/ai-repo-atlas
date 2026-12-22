# cogitator-ai/Cogitator-AI

⭐ 45 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/cogitator-ai/Cogitator-AI) · [官网](https://cogitator.app) · 组织维护

**自托管 TypeScript 运行时：构建可运行于自有基础设施的 LLM agent**

Cogitator 是一个 TypeScript 编写的 LLM agent 运行时，跑在用户自己的基础设施上。核心抽象为 Agent、tool() 与 Cogitator，从单 agent 与若干工具起步，可扩展到多 agent swarm、durable workflow 以及经 HTTP/MCP/A2A 暴露的 agent 服务。支持 12 个 provider（含本地模型），@cogitator-ai/core 依赖数为 7。工具以 Zod 定义类型，提供权限引擎、Docker/WASM 沙箱、基于 Redis/Postgres 的检查点与断点恢复、记忆与混合检索、Studio 调试界面（trace/成本/审批）。以 npm 包与项目脚手架分发，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 12 个 LLM provider，改模型字符串即可切换
- 8 种 swarm 策略与带人工审批的 DAG workflow
- Redis/Postgres 检查点支持崩溃后从上一步恢复运行
- MCP 客户端/服务端与 A2A 双向支持，兼容 Claude Code 规则/插件/钩子格式

## 适用场景

- 在自有服务器上构建带记忆与工具调用的对话 agent
- 搭建多 agent 协作的内容流水线或任务看板团队
- 构建需要断点恢复和审批的长期运行工作流
- 将 agent 挂载为 REST API 或 MCP/A2A 服务

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L22: Cogitator is a TypeScript runtime for LLM agents that runs on your own infrastructure. Start with one agent and a c
> L24: It works with 12 providers, from OpenAI, Anthropic and Google to local models through Ollama, and `@cogitator-ai/co
> L78: - **Speaks the protocols.** MCP as client and server (2026-07-28 with multi round-trip requests, tasks, OAuth and M

## 星数曲线

```mermaid
xychart-beta
    title "cogitator-ai/Cogitator-AI 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-20", "2026-12-22"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 45]
```

2026-11-23 43 → 2026-12-22 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `e239d00e492c` · [字段定义](../../DATASET.md)*
