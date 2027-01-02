# langgenius/graphon

⭐ 95 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/langgenius/graphon) · 组织维护

**面向 agentic AI 工作流的 Python 图执行引擎**

Graphon 是一个 Python 图执行引擎，用于编排 agentic AI 工作流。核心机制包括基于队列的事件驱动 Engine 编排、图的解析/校验与流式构建 API、帧级运行时状态与共享工作流状态、内置常见工作流模式的节点实现，以及带 Slim LLM 节点的 DSL 导入。另提供 HTTP、文件、工具调用与人工输入的集成协议和可扩展的引擎层。README 未给出具体安装命令，要求读者遵循开发环境搭建文档后运行 Slim LLM 示例。采用 Apache-2.0 许可。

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

- 基于队列的事件驱动 Engine 编排
- 图解析、校验与流式图构建 API
- DSL 导入并支持 Slim LLM 节点
- HTTP、文件、工具、人工输入集成协议

## 适用场景

- 构建基于图结构的 agent 工作流编排
- 导入 DSL 定义并运行包含 LLM 节点的图
- 需要人工输入节点的人工参与式工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Graphon is a Python graph execution engine for agentic AI workflows.
> L11: - DSL import support with Slim-backed LLM nodes

## 星数曲线

```mermaid
xychart-beta
    title "langgenius/graphon 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-20", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 90 --> 96
    line [91, 92, 93, 92, 94, 95, 95]
```

2026-12-04 91 → 2027-01-02 95（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `a70cc203ea9d` · [字段定义](../../DATASET.md)*
