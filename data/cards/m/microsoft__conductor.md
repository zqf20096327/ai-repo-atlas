# microsoft/conductor

⭐ 533 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/microsoft/conductor) · 组织维护

**多智能体工作流编排 CLI：用 YAML 定义并运行 agent 流水线**

Microsoft 出品的 Python CLI，用于定义和运行多智能体工作流：在单个 YAML 文件中声明 agent、提示词与路由，路由由 Jinja2 模板与条件表达式驱动，不依赖 LLM 决定执行路径。支持并行执行、子工作流组合、shell/MCP 步骤、人工介入节点、迭代与超时限制、Web 仪表盘与 TUI 舰队管理、OpenTelemetry 追踪导出。后端可切换 GitHub Copilot、Anthropic Claude、Claude Agent SDK、NousResearch Hermes 或 Azure Container Apps 沙箱。要求 Python 3.12+，通过安装脚本、uv tool、pipx 或 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 定义多 agent 工作流，条件路由无需 LLM 参与、不消耗 token
- 多 provider 可切换：GitHub Copilot / Anthropic Claude / Claude Agent SDK / Hermes / Azure Container Apps
- 并行执行、for_each 动态扇出与可复用子工作流
- Web 仪表盘实时 DAG 可视化，TUI 舰队管理所有运行中的进程

## 适用场景

- 搭建可版本控制的代码评审多 agent 流水线
- 先研究后综合、先规划后实现的 agent 循环任务
- 在 CI 与本地以相同方式运行同一份工作流定义
- 通过 MCP 步骤确定性调用工具，不消耗提示词 token

## 场景标签

`Agent 框架` `多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L10: Conductor makes multi-agent workflows — code review pipelines, research-then-synthesize flows, plan-then-implement 
> L13: - **Deterministic** — Routing uses Jinja2 templates and expression evaluation. First matching condition wins. No LL
> L18: - **YAML-based workflows** - Define multi-agent workflows in readable YAML

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/conductor 星数(近 20 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 504 --> 535
    line [506, 507, 509, 510, 511, 510, 512, 515, 516, 518, 521, 524, 526, 527, 529, 530, 531, 532, 533, 533]
```

2026-11-25 506 → 2026-12-24 533（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `123fa9715748` · [字段定义](../../DATASET.md)*
