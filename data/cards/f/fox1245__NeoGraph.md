# fox1245/NeoGraph

⭐ 13 · C++ · MIT · 推送 2026-12-01 · [GitHub](https://github.com/fox1245/NeoGraph) · [官网](https://fox1245.github.io/NeoGraph/) · 个人维护

**C++20 图工作流 agent 引擎库，供开发者在 C++/Python 中编排图**

NeoGraph 提供 C++20 与 Python（PyPI wheel）双语言接口的图工作流引擎：节点执行工作，命名状态通道保存数据，边决定调度顺序，支持循环、分支、并行扇出、重试、逐步检查点持久化与人工审批暂停/恢复。核心由 GraphEngine 与 ProgramRuntime 组成，后者用受限 JavaScript 程序在预算内协调多个图。可选组件包括 MCP/A2A/ACP/gRPC 服务器与客户端、SQLite/PostgreSQL 检查点存储及基于 SchemaProvider SDK 的模型调用。README 标注当前为 alpha（0.16.0），C++ 二进制接口在 0.x 间可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- C++20 与 Python 双接口的图工作流引擎（Pregel 风格 superstep 调度）
- 检查点存储（SQLite/PostgreSQL）与人工审批暂停/恢复
- MCP、A2A、ACP、gRPC 服务器与客户端组件
- ProgramRuntime：受限 JavaScript 程序在预算内协调多个图

## 适用场景

- 在 C++ 服务内构建带显式状态的 agent 或管线工作流
- 通过 MCP/A2A/ACP 将工作流暴露给其他 agent 与工具
- 需要检查点、重试与人工审批环节的长流程编排

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: NeoGraph is a C++20 library for running workflows that you describe as graphs. Nodes do the work, named state chann
> L15: The same engine is available from C++ and from Python (`pip install neograph-engine`). Optional components add mode
> L19: - Python and C++ developers who build agent or pipeline workflows with explicit state: loops, branches, parallel fa

## 星数曲线

```mermaid
xychart-beta
    title "fox1245/NeoGraph 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2026-12-04 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `96671f0a75a2` · [字段定义](../../DATASET.md)*
