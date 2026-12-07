# langgenius/graphon

⭐ 91 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/langgenius/graphon) · 组织维护

**面向 agentic AI 工作流的 Python 图执行引擎**

Graphon 是一个 Python 图执行引擎，用于运行 agentic AI 工作流。机制上采用基于队列的 Engine 编排与事件驱动执行，支持图的解析、校验和流式构建，运行时状态由 Frame 持有并共享工作流执行状态；内置常见工作流模式的节点实现，支持 DSL 导入（含 Slim 后端的 LLM 节点），提供 HTTP、文件、工具与人工输入的集成协议，引擎层可扩展。采用 Apache-2.0 许可，入门需先完成开发环境搭建后运行 Slim LLM 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于队列的 Engine 编排与事件驱动执行
- 图解析、校验与流式图构建 API
- DSL 导入支持，含 Slim 后端的 LLM 节点
- HTTP、文件、工具与人工输入集成协议

## 适用场景

- 编排多节点 agentic AI 工作流
- 从 DSL 定义导入并执行工作流图
- 在流程中接入工具调用与人工确认节点

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Graphon is a Python graph execution engine for agentic AI workflows.
> L7: - Queue-based `Engine` orchestration with event-driven execution

## 星数曲线

```mermaid
xychart-beta
    title "langgenius/graphon 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-27", "2026-12-07"]
    y-axis "stars" 84 --> 92
    line [85, 86, 88, 89, 90, 91, 91]
```

2026-11-07 85 → 2026-12-07 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `3e58b9d102e8` · [字段定义](../../DATASET.md)*
