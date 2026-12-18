# langgenius/graphon

⭐ 93 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/langgenius/graphon) · 组织维护

**面向开发者的 agentic AI 工作流图执行引擎**

Graphon 是一个 Python 编写的图执行引擎，用于运行 agentic AI 工作流。核心机制包括：基于队列、事件驱动的 Engine 编排；图的解析、校验与流式构建 API；帧级运行时状态与共享工作流状态管理；内置常用工作流模式的节点实现；DSL 导入并配套 Slim LLM 节点；HTTP、文件、工具与人工输入等集成协议；支持扩展引擎层与外部命令通道。README 未给出安装包或 PyPI 安装方式，需按开发指南完成环境搭建。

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

- 基于队列、事件驱动的图执行编排
- DSL 导入并配套 Slim LLM 节点
- HTTP、文件、工具与人工输入集成协议
- 内置常用工作流模式的节点实现

## 适用场景

- 构建多节点 agentic AI 工作流并编排执行
- 将 DSL 定义的工作流导入并运行
- 在工作流中接入 HTTP、文件、工具与人工输入

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Graphon is a Python graph execution engine for agentic AI workflows.
> L7: - Queue-based `Engine` orchestration with event-driven execution

## 星数曲线

```mermaid
xychart-beta
    title "langgenius/graphon 星数(近 5 点)"
    x-axis ["2026-11-19", "2026-11-27", "2026-12-09", "2026-12-12", "2026-12-18"]
    y-axis "stars" 89 --> 94
    line [90, 91, 92, 93, 93]
```

2026-11-19 90 → 2026-12-18 93（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `26a9c1f5dac0` · [字段定义](../../DATASET.md)*
