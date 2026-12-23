# skein-js/skein-js

⭐ 25 · TypeScript · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/skein-js/skein-js) · [官网](https://skein.js.org/) · 组织维护

**自托管 LangGraph.js agent 的开源 TypeScript 运行时**

skein-js 为 LangGraph.js 定义的图提供托管后端：以 Agent Protocol HTTP/SSE API 形式暴露 agent，提供会话状态与长期记忆（Postgres/SQLite 持久化）、流式输出、人工审批与检查点、后台任务与调度、webhook 通道以及自带控制台。可作为 LangGraph CLI 的替换（skein dev），保留 langgraph.json 与现有客户端；支持共享服务器、嵌入既有 Express/Fastify/NestJS/Next.js 后端或本地应用三种部署方式。Apache-2.0 许可，当前状态为 pre-alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 会话状态、长期记忆与 Postgres/SQLite 持久化
- 人工审批（interrupts）、检查点回溯与后台任务/调度
- 兼容 LangGraph CLI 与 LangGraph SDK/Agent Chat UI 客户端
- 自带控制台用于测试、审批管理与对话检查

## 适用场景

- 在自有服务器上自托管 LangGraph.js agent 服务
- 把 agent 嵌入现有 Express/Next.js 等后端应用
- 在 Electron/CLI/守护进程中以单进程运行本地 agent
- 构建需人工审批环节的面向客户助手或工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: skein-js is an open-source TypeScript runtime for hosting
> L21: your infrastructure or inside an application you already ship. It is an Apache-2.0 alternative to

## 星数曲线

```mermaid
xychart-beta
    title "skein-js/skein-js 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-04", "2026-12-10", "2026-12-22", "2026-12-23"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 25, 25]
```

2026-11-24 23 → 2026-12-23 25（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b194b1145679` · [字段定义](../../DATASET.md)*
