# cogitator-ai/Cogitator-AI

⭐ 45 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cogitator-ai/Cogitator-AI) · [官网](https://cogitator.app) · 组织维护

**自托管 TypeScript 运行时：构建/运行生产级 LLM agent**

Cogitator 是一个运行在自有基础设施上的 TypeScript LLM agent 运行时，面向工程师。核心 API 为 `Agent`、`tool()` 和 `Cogitator`，工具用 Zod 定义并经 JSON Schema 校验。内置 12 个 LLM provider，支持多 agent 协同（8 种 swarm 策略）、带检查点的持久化工作流、权限规则引擎、OS/Docker/WASM 沙箱、MCP 客户端与服务端、A2A 双向协议，以及带溯源的记忆与 BM25+向量混合检索。配套 Studio 调试器展示 trace、成本与审批，traces 可导出 OpenTelemetry 与 Langfuse。核心理念是同一套 API 从单 agent 扩展到 swarm 与 HTTP/MCP/A2A 服务。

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

- 内置 12 个 LLM provider，切换只需改模型字符串
- Redis/Postgres 检查点的持久化工作流与崩溃可恢复的 agent run
- MCP 双向、A2A、AG-UI、OpenAI 兼容 API 多协议支持
- macOS Seatbelt / Linux bubblewrap 的 OS 级沙箱与权限规则引擎

## 适用场景

- 在自己的服务器上运行带审批与审计日志的生产 agent
- 构建多 agent 协作的流水线或任务板团队
- 搭建带记忆、RAG 与知识图谱的长期对话应用
- 用 cron/webhook 触发的定时 agent 任务

## 场景标签

`Agent 框架` `多智能体` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L22: Cogitator is a TypeScript runtime for LLM agents that runs on your own infrastructure. Start with one agent and a c
> L78: - **Speaks the protocols.** MCP as client and server (2026-07-28 with multi round-trip requests, tasks, OAuth and M

## 星数曲线

```mermaid
xychart-beta
    title "cogitator-ai/Cogitator-AI 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-20", "2027-01-02"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-12-04 44 → 2027-01-02 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `ebcde1eaaa14` · [字段定义](../../DATASET.md)*
