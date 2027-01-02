# microsoft/conductor

⭐ 538 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/conductor) · 组织维护

**用 YAML 定义并运行多 agent 工作流的 CLI 工具**

Conductor 是微软发布的命令行工具，用于定义和运行多 agent 工作流（如代码评审流水线、研究-综合流程、计划-实现循环）。工作流以单个 YAML 文件定义，路由基于 Jinja2 模板和表达式求值，首个匹配条件生效，编排循环中不使用 LLM。支持多个 provider（GitHub Copilot、Anthropic Claude 等）、并行执行、子工作流组合、脚本步骤、MCP 步骤、人机协作暂停、Web 仪表盘、OpenTelemetry 追踪。安装依赖 Python 3.12+ 与 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 定义多 agent 工作流，确定性路由（Jinja2 表达式，无 LLM 参与编排）
- 支持多 provider 切换：GitHub Copilot、Anthropic、Claude Agent SDK 等
- 并行执行、子工作流组合、MCP 步骤与脚本步骤
- Web 仪表盘 DAG 可视化与 OpenTelemetry 追踪导出

## 适用场景

- 搭建可复现、版本化的多 agent 代码评审流水线
- 在 CI 中以相同方式运行本地定义的 agent 工作流
- 需要人工决策环节的多 agent 流程编排
- 通过仪表盘监控运行中的工作流状态与开销

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: A CLI tool for defining and running multi-agent workflows with the GitHub Copilot SDK and Anthropic Claude.
> L13: - **Deterministic** — Routing uses Jinja2 templates and expression evaluation. First matching condition wins. No LL

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/conductor 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 508 --> 540
    line [510, 512, 515, 516, 518, 521, 524, 526, 527, 529, 530, 531, 532, 533, 534, 536, 538, 538]
```

2026-12-03 510 → 2027-01-02 538（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2f32e25ec7ff` · [字段定义](../../DATASET.md)*
