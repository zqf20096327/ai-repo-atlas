# langgenius/graphon

⭐ 91 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/langgenius/graphon) · 组织维护

**面向 agentic AI 工作流的 Python 图执行引擎**

Graphon 是一个 Python 图执行引擎，用于编排 agentic AI 工作流。提供基于队列的 Engine 编排与事件驱动执行、图的解析/校验与流式构建、Frame 级运行时状态管理，内置常见工作流模式的节点实现，支持 DSL 导入与基于 Slim 的 LLM 节点，以及 HTTP、文件、工具、人工输入等集成协议。README 说明仓库仍在演进中，已含可运行的端到端示例；安装方式指向开发环境搭建文档，未给出直接命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于队列的 Engine 编排与事件驱动执行
- 图解析、校验与流式图构建
- DSL 导入支持与 Slim-backed LLM 节点
- HTTP、文件、工具、人工输入集成协议

## 适用场景

- 构建基于图的 agent 工作流编排
- 在 Python 中定义并执行带状态的多节点流程
- 通过 DSL 导入复用工作流定义

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Graphon is a Python graph execution engine for agentic AI workflows.
> L6: engine, built-in workflow nodes, model runtime abstractions, integration

## 星数曲线

```mermaid
xychart-beta
    title "langgenius/graphon 星数(近 9 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-27", "2026-12-04"]
    y-axis "stars" 84 --> 92
    line [85, 86, 85, 86, 88, 89, 90, 91, 91]
```

2026-11-01 85 → 2026-12-04 91（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `f4aafef595ee` · [字段定义](../../DATASET.md)*
