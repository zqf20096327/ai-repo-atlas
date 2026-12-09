# microsoft/conductor

⭐ 521 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/microsoft/conductor) · 组织维护

**面向开发者的多 agent 工作流编排 CLI，用 YAML 定义可复现流程**

Conductor 是一个 Python CLI 工具，用于定义和运行多 agent 工作流（代码评审流水线、研究-综合、计划-实现等）。核心机制是：在单个 YAML 文件中声明 agent、提示词与路由，路由用 Jinja2 模板和表达式求值完成，编排层不含 LLM 调用；支持并行执行、子工作流组合、shell/MCP 步骤、人在回路审批、安全限制（最大迭代/超时）、Web 仪表盘与 OpenTelemetry 追踪。安装需 Python 3.12+，提供 curl 安装脚本与 uv/pipx/pip 途径。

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

- YAML 定义多 agent 工作流，Jinja2 条件路由，编排层无 LLM token 消耗
- 支持并行执行、for_each 动态分组与可复用子工作流
- Web 仪表盘实时 DAG 可视化，Fleet Manager TUI 管理运行中的进程
- OpenTelemetry 追踪导出至 OTLP 收集器（Jaeger/Tempo）

## 适用场景

- 把代码评审流水线定义成版本控制的 YAML 并在本地与 CI 同样运行
- 需要确定性和可复现的多 agent 研究或计划-实现流程
- 团队需要在关键节点插入人工审批的多 agent 流程

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: A CLI tool for defining and running multi-agent workflows with the GitHub Copilot SDK and Anthropic Claude.
> L10: Conductor makes multi-agent workflows — code review pipelines, research-then-synthesize flows, plan-then-implement 
> L13: - **Deterministic** — Routing uses Jinja2 templates and expression evaluation. First matching condition wins. No LL

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/conductor 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 492 --> 523
    line [494, 497, 498, 502, 503, 505, 506, 507, 506, 507, 509, 510, 511, 510, 512, 515, 516, 518, 521]
```

2026-11-08 494 → 2026-12-09 521（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `c5928a8f3685` · [字段定义](../../DATASET.md)*
