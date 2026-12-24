# QuintinShaw/pi-dynamic-workflows

⭐ 624 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/QuintinShaw/pi-dynamic-workflows) · [官网](https://quintinshaw.github.io/pi-dynamic-workflows/) · 个人维护

**Pi 的动态工作流扩展：单条提示编排多子代理并路由模型**

面向 Pi 编码代理的扩展包，将一条请求编译为确定性 JavaScript 编排脚本，以 agent()/parallel()/pipeline() 等原语把任务分发给最多 16 并发、1000 总量的子代理，按 small/medium/big 或指定 provider/model 路由，支持 git worktree 隔离、中断后按日志前缀重放的恢复、逐会话 token 与成本计量、进度面板与 /workflows 命令控制，内置 deep-research、adversarial-review、multi-perspective、code-review 等 5 种模式。通过 npm 安装，运行于 Pi 交互环境。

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

- 确定性 JavaScript 编排脚本（agent/parallel/pipeline/phase 原语）
- 按模型层级（small/medium/big）或指定 provider/model 逐代理路由
- 中断恢复的日志式重放（longest-unchanged-prefix / replay-completed）
- verify/judgePanel/loopUntilDry/completenessCheck 质量模式可组合

## 适用场景

- 对整个代码库做路由级安全审计或大范围重构
- 多视角并行代码评审并由怀疑式审查者质证结论
- 带来源核验与引用的深度研究任务
- 中断后重放已完成代理、复用 token 继续跑完工作流

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L11: Turn one request into a JavaScript orchestration script that fans work out across isolated subagents, routes each t
> L37: 1. **Orchestrate** — Pi writes a deterministic JavaScript workflow with `agent()`, `parallel()`, `pipeline()`, and 
> L53: - **Per-agent model routing** — use `small`, `medium`, or `big` tiers, or choose an exact provider/model and thinki

## 星数曲线

```mermaid
xychart-beta
    title "QuintinShaw/pi-dynamic-workflows 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 594 --> 626
    line [596, 602, 604, 605, 606, 605, 608, 611, 612, 611, 612, 615, 619, 621, 622, 621, 620, 621, 622, 624, 623, 623]
```

2026-11-25 596 → 2026-12-24 623（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `63c8c295e3f6` · [字段定义](../../DATASET.md)*
