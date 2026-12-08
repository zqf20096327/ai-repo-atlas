# microsoft/conductor

⭐ 521 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/microsoft/conductor) · 组织维护

**用 YAML 定义并运行多 Agent 工作流的 CLI 编排工具**

微软出品的命令行工具，基于 GitHub Copilot SDK 与 Anthropic Agents SDK 定义和运行多 Agent 工作流。工作流以单一 YAML 文件声明 Agent、提示词与路由，路由用 Jinja2 表达式求值实现确定性，不消耗编排决策的 token。支持并行执行、子工作流组合、shell/MCP 脚本步骤、条件路由、人机协同暂停、迭代与超时限制、Web 仪表盘与 OpenTelemetry 追踪。提供 curl 安装脚本及 uv/pipx/pip 从 GitHub 源码安装方式，要求 Python 3.12+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 定义多 Agent 工作流，Jinja2 条件路由，无 LLM 参与编排决策
- 多后端：GitHub Copilot、Anthropic Claude、Claude Agent SDK、NousResearch Hermes、Azure Container Apps 沙箱（后两者实验性）
- 并行执行、子工作流组合、MCP 步骤与 human-in-the-loop 暂停
- Web 仪表盘 DAG 可视化、Fleet Manager TUI、OpenTelemetry 追踪导出

## 适用场景

- 把代码评审流水线定义成可版本控制、可在 CI 复现的 YAML 工作流
- 搭建先研究后综合、先计划后实现的确定性多 Agent 流程
- 用仪表盘监控运行中的工作流并处理人工审批节点

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Conductor makes multi-agent workflows — code review pipelines, research-then-synthesize flows, plan-then-implement 
> L13: - **Deterministic** — Routing uses Jinja2 templates and expression evaluation. First matching condition wins. No LL
> L18: - **YAML-based workflows** - Define multi-agent workflows in readable YAML

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/conductor 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 478 --> 521
    line [481, 494, 497, 498, 502, 503, 505, 506, 507, 506, 507, 509, 510, 511, 510, 512, 515, 516, 518, 518]
```

2026-11-07 481 → 2026-12-08 518（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `21e2c8390b2e` · [字段定义](../../DATASET.md)*
