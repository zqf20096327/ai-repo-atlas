# cogitator-ai/Cogitator-AI

⭐ 45 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/cogitator-ai/Cogitator-AI) · [官网](https://cogitator.app) · 组织维护

**自托管 TypeScript Agent 运行时：多模型、工具审批、持久化工作流**

面向工程团队的 LLM Agent 运行时，以 `@cogitator-ai/core` npm 包提供，运行在用户自有基础设施上。核心机制包括：Zod 类型化工具、8 种多 Agent 协作策略、基于 Redis/Postgres 的检查点与断点恢复、macOS Seatbelt/Linux bubblewrap/OS 级沙箱、Docker/WASM 沙箱、6 种存储后端的混合检索记忆、MCP 与 A2A 双向协议支持。配套 Studio 调试面板展示轨迹、成本与审批。兼容 Claude Code 的权限规则、子代理、hooks 与插件格式。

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

- 8 种 swarm 策略（层级、共识、辩论、拍卖等）与 DAG 工作流
- 检查点持久化到 Redis/Postgres，崩溃后从上一步恢复且不重复执行工具
- MCP 客户端/服务端与 Google A2A 双向支持，OpenAI 兼容 API
- 兼容 Claude Code 的权限规则、子代理、hooks 与插件格式

## 适用场景

- 搭建带记忆与工具调用的自托管聊天机器人与研究助手
- 构建多 Agent 团队协作与 map-reduce 数据处理流水线
- 为代码库部署带权限审批与沙箱的编码 Agent
- 实现崩溃后可恢复、可回滚文件编辑的持久化 Agent 任务

## 场景标签

`Agent 框架` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L22: Cogitator is a TypeScript runtime for LLM agents that runs on your own infrastructure. Start with one agent and a c
> L24: It works with 12 providers, from OpenAI, Anthropic and Google to local models through Ollama, and `@cogitator-ai/co
> L45: - **16 presets**: agent, personal assistant, memory, Express, Hono or Tetsu API, Next.js chat, messaging bot, RAG, 

## 星数曲线

```mermaid
xychart-beta
    title "cogitator-ai/Cogitator-AI 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-20", "2026-12-24"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 45]
```

2026-11-25 43 → 2026-12-24 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `08aa4da2be00` · [字段定义](../../DATASET.md)*
