# transparent-pegasus/herdrpowers

⭐ 16 · Shell · MIT · 推送 2026-12-23 · [GitHub](https://github.com/transparent-pegasus/herdrpowers) · 个人维护

**为 herdr 多面板 AI 编码 agent 提供协作工作流的插件**

改编自 obra/superpowers 的开发工作流插件，运行于 herdr 终端环境：由编排者（orchestrator）将规划、实现、测试、评审任务自动委派到各 agent 面板。核心机制包括任务委派到空闲面板或新子 agent、测试作者与实现者角色分离、基于 `.herdrpowers/config.yaml` 的路由与 profile 配置，以及通过 worktree 支持并行执行。提供 full_cycle/quick/plan/execute 等命令工作流。要求 herdr 支持 `--skill`；规划、TDD 等技能也可在 herdr 之外使用。以 MIT 许可发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编排者向 agent 面板自动委派任务
- 测试作者与实现者角色分离可配置
- execute_parallel 在独立 worktree 中并行执行
- 支持 Claude Code、Codex、Cursor、OpenCode、Antigravity 五种安装方式

## 适用场景

- 在多个 agent 面板间协调规划与实现工作流
- 让实现与测试由不同 agent 角色分别承担
- 在多个 worktree 中并行推进独立任务轨道

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Development workflows for AI coding agents in herdr,
> L6: Coordinates planning, implementation, testing, and review across agent panes.
> L144: Pane delegation requires herdr with `herdr --skill` support and available agent panes.

## 星数曲线

```mermaid
xychart-beta
    title "transparent-pegasus/herdrpowers 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-23", "2026-12-29"]
    y-axis "stars" 13 --> 17
    line [14, 15, 16, 16]
```

2026-11-30 14 → 2026-12-29 16（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e91a141360cb` · [字段定义](../../DATASET.md)*
