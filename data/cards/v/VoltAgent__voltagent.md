# VoltAgent/voltagent

⭐ 11,222 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/VoltAgent/voltagent) · [官网](https://voltagent.dev) · 组织维护

**TypeScript AI Agent 框架与运维平台，助开发者构建多智能体系统**

VoltAgent 由两部分组成：开源 TypeScript Agent 框架（@voltagent/core 提供记忆、RAG、Guardrails、工具注册、MCP 连接、语音、工作流引擎、Supervisor/Sub-Agent 多智能体协调、可恢复流式输出、Evals）和 VoltOps Console（云端或自托管，提供可观测性、追踪、日志、提示词管理、部署、触发器与监控）。通过 create-voltagent-app CLI 创建项目，npm run dev 启动本地服务器，并在 Console 中聊天与调试。MIT 许可，提供交互式教程、文档与示例仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 框架提供 Workflow 引擎、Supervisor/Sub-Agent 多智能体协调与 Zod 类型化工具注册
- 通过改配置切换 OpenAI、Anthropic、Google 等 provider，不改 agent 逻辑
- VoltOps Console 提供执行追踪、日志、Prompt Builder、部署与 Evals，支持云端与自托管
- 提供 MCP docs server 供 Claude/Cursor/Windsurf 等 AI 编码助手读取文档

## 适用场景

- 用 TypeScript 构建带记忆和工具的多智能体应用
- 在生产环境监控和调试 agent 的执行链路与性能
- 用工作流引擎实现含人工审批的多步骤自动化
- 通过知识库给 agent 接入私有文档做 RAG 问答

## 场景标签

`Agent 框架` `多智能体` `LLM 可观测性` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L23: VoltAgent is an end-to-end AI Agent Engineering Platform that consists of two main parts:
> L32: With the open-source framework, you can build intelligent agents with memory, tools, and multi-step workflows while
> L149: VoltOps Console is the platform side of VoltAgent, providing observability, automation, and deployment so you can 

## 星数曲线

```mermaid
xychart-beta
    title "VoltAgent/voltagent 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 10991 --> 11243
    line [11012, 11014, 11016, 11021, 11022, 11028, 11031, 11047, 11058, 11067, 11075, 11084, 11100, 11119, 11124, 11135, 11143, 11158, 11165, 11170, 11179, 11188, 11195, 11200, 11206, 11216, 11222]
```

2026-11-26 11,012 → 2026-12-25 11,222（+210）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `deefa5c6f3af` · [字段定义](../../DATASET.md)*
