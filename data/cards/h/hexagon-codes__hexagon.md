# hexagon-codes/hexagon

⭐ 16 · Go · Apache-2.0 · 推送 2026-11-10 · [GitHub](https://github.com/hexagon-codes/hexagon) · [官网](https://hexclaw.net) · 组织维护 · 中文 README

**Go 开发者构建 AI Agent 的框架组件库**

Hexagon 是一个 Go 语言 AI Agent 框架，围绕并发执行、扩展性、任务编排、可观测性、安全性等维度提供组件：工具调用、Graph/Chain/Workflow 编排、多 Agent 团队与 AgentTool 组合、RAG 引擎、持久化运行时（per-tool exactly-once 快照与 Resume）、MCP 与 Google A2A 协议、OpenTelemetry 追踪。以 Go 库形式分发，配套 ai-core/toolkit/hexagon-ui 生态仓库与 Dev UI 调试界面；README 注明 v0.6.0 为本地交付目标，公共代理可解析性尚待核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 Graph、Chain、Workflow、Planner 任务编排模块
- 持久化运行时支持 per-tool exactly-once 快照与中断恢复
- 实现 Google A2A 协议与 MCP，支持 Agent 间标准化通信
- 智能模型路由按任务类型选择模型，含 20+ 模型能力档案

## 适用场景

- 用 Go 构建带工具调用的 ReAct Agent
- 搭建多 Agent 协作系统并通过 A2A 暴露服务
- 构建需要中断恢复与预算控制的长时间任务 Agent
- 开发带 RAG 与结构化输出的文档处理流程

## 场景标签

`Agent 框架` `多智能体` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: 项目围绕 **易用性、并发执行、扩展性、任务编排、可观测性、安全性** 六个维度，为 Go 开发者提供构建 AI Agent 的框架组件。
> L32: |**hexagon**|AI Agent 框架核心 (编排、RAG、Graph、Hooks)|github.com/hexagon-codes/hexagon|

## 星数曲线

```mermaid
xychart-beta
    title "hexagon-codes/hexagon 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-01 15 → 2026-12-30 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `582f1d10dd62` · [字段定义](../../DATASET.md)*
