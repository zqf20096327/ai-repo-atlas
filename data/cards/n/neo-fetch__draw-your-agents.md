# neo-fetch/draw-your-agents

⭐ 28 · TypeScript · AGPL-3.0 · 推送 2026-11-11 · [GitHub](https://github.com/neo-fetch/draw-your-agents) · [官网](https://neo-fetch.github.io/draw-your-agents/) · 个人维护

**给开发者拖拽设计 agent 工作流并编译为 Python 项目**

浏览器内运行的 AI agent 图形化构建器：在 React Flow 画布上拖拽 8 种节点类型组成 agent 图，全部输入归一为版本化 JSON Graph IR，经校验后编译为可独立运行的 Python 项目，支持 Google ADK（默认）与 LangGraph 两种代码生成目标，并提供 draw.io XML 导入（开发中）、critic/reviser 循环节点、变量芯片与工具库。导出为 .zip 项目脚手架，由用户在自己的基础设施上运行，项目自身不执行工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 Graph IR 编译到 Google ADK 与 LangGraph 两种目标项目
- generate→critique→revise 循环节点，LLM critic 审批终止
- 变量芯片自动接线 inputSchemaRef，支持嵌套 pydantic 模型
- 浏览器内运行，导出后零锁定的框架原生源码

## 适用场景

- 用画布设计多 agent 工作流并导出 LangGraph 工程
- 为 Google ADK 生成带 critic 循环的动态工作流代码
- 把 draw.io 流程图转换为可运行的 agent 项目

## 场景标签

`Agent 框架` `多智能体` `代码生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: A visual builder that compiles drag-and-drop agent graphs into runnable Python projects for **two targets from one c
> L18: - **Two codegen targets, one graph** — Compile the same IR to a **Google ADK** project (default) or a **LangGraph**
> L46: - **Two targets from one IR** — A single `compile(ir, { target })` emits a **Google ADK** project (default) or a **

## 星数曲线

```mermaid
xychart-beta
    title "neo-fetch/draw-your-agents 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-21", "2026-12-24"]
    y-axis "stars" 25 --> 29
    line [27, 26, 27, 28, 28]
```

2026-11-25 27 → 2026-12-24 28（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6eabed892a51` · [字段定义](../../DATASET.md)*
