# RailtownAI/railtracks

⭐ 238 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/RailtownAI/railtracks) · [官网](https://docs.railtracks.org/) · 组织维护

**Python agent 框架：开发者组装自有 agent harness**

Railtracks 是一个 Python agent 框架，用于构建 agents 与 harness。全部组件为普通 Python 对象：工具调用循环、函数工具与 MCP 服务器接入、上下文管理、权限与预算控制（MaxCalls/Timeout/human-in-the-loop 校验器）、可回放的运行记录。不使用 YAML 或 DSL，执行顺序用标准 Python 控制流表达。通过 rt.llm 统一接口接入多家模型服务商，内置本地运行的实时可视化 observability 与 rt.evaluations 评测模块，另有 decision node 一次调用返回校准概率用于分类/路由。MIT 许可，从 PyPI 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类原语：Loop、Tool surface、Context、Controls、Record，按需组合
- 任意 Python 函数自动转为工具，支持 MCP 协议
- 本地可视化 agent 运行与评测，无需注册
- decision node 用单次调用返回校准概率而非生成文本

## 适用场景

- 构建带人工审批与审计记录的操作型 agent
- 搭建代码编辑或研究检索类 harness 示例
- 为 agent 添加分类、路由、评分等决策步骤
- 在本地可视化检查 agent 运行过程

## 场景标签

`Agent 框架` `LLM 可观测性` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L26: Railtracks is a Python **agent framework** for building your own **agents and/or harness**. Every piece is an ordin
> L45: |**Tool surface**|What the agent can actually do|`rt.function_node`, `rt.ToolManifest` for agents-as-tools, `rt.con

## 星数曲线

```mermaid
xychart-beta
    title "RailtownAI/railtracks 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-20", "2026-11-21", "2026-11-30", "2026-12-13", "2026-12-20", "2026-12-24"]
    y-axis "stars" 232 --> 239
    line [235, 233, 234, 235, 237, 238, 238]
```

2026-11-17 235 → 2026-12-24 238（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `b7dd28c1026d` · [字段定义](../../DATASET.md)*
