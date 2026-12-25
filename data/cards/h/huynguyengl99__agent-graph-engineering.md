# huynguyengl99/agent-graph-engineering

⭐ 21 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/huynguyengl99/agent-graph-engineering) · [官网](https://huynguyengl99.github.io/series/agent-graph-engineering/) · 个人维护

**LLM Agent 生产化参考实现：客服工单场景的声明式图执行**

以客服工单场景呈现的 LLM Agent 系统参考实现，含三个服务：Django 业务后端、FastAPI Agent 服务、React 前端。Agent 流程声明为 LangGraph 图，用 Pydantic AI 提供类型化 Agent；服务边界由生成的 OpenAPI/AsyncAPI 契约约束；不可逆操作（如退款）在执行前暂停等待人工审批；每个图节点生成 span 的追踪与每 run 成本统计，可转发至 OTLP 收集器；含 evals（黄金集与级联评审）。README 明确列出部署前需自行补充的事项（TLS、密钥、迁移策略等）与已知缺口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 流程为 LangGraph 声明式图，可导出 Mermaid 并在应用内渲染
- 不可逆工具调用在执行前暂停人工审批，审批可跨 socket/进程恢复
- OpenAPI 与 AsyncAPI 自动生成，`just gen` 后编译器指出破坏处
- 无 API key 时内置脚本模型驱动全流程，图/路由/审批/流式行为一致

## 适用场景

- 参考它搭建需要人工审批环节的 Agent 工单/客服系统
- 学习 LangGraph + Pydantic AI 的类型化 Agent 工程结构
- 为 Agent 系统搭建基于生成契约的服务边界与追踪/评测

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A support desk where an AI agent works the tickets, built as a reference for how to put one in production.**
> L63: |`agent/`|FastAPI, LangGraph, Pydantic AI, chanx|8001|
> L94: |**Flow as a declared graph**|Adding a capability is a node and an edge, not another condition threaded through an 

## 星数曲线

```mermaid
xychart-beta
    title "huynguyengl99/agent-graph-engineering 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-26 20 → 2026-12-25 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4ae901196fe0` · [字段定义](../../DATASET.md)*
