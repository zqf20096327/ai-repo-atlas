# QuintinShaw/pi-dynamic-workflows

⭐ 621 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/QuintinShaw/pi-dynamic-workflows) · [官网](https://quintinshaw.github.io/pi-dynamic-workflows/) · 个人维护

**面向 Pi 的动态子代理编排扩展：一个提示分发为多代理工作流**

Pi 编辑器的扩展包，把单个请求编译为确定性的 JavaScript 编排脚本，通过 agent()/parallel()/pipeline() 等运行时函数将任务分发给最多 16 个并发、1000 个总计的隔离子代理会话，支持按 small/medium/big 层级或指定 provider/model 路由模型、git worktree 分支隔离、日志式断点续跑（复用已完成调用）、逐代理 token 与成本计量、/workflows 交互面板与后台运行控制。内置 deep-research、code-review 等 5 种模式，关键词 workflow 触发或命令显式调用。以 npm 包形式通过 pi install 安装。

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

- agent()/parallel()/pipeline() 等 JavaScript 运行时编排原语，含 verify/judgePanel 等质量模式
- 按层级或指定 provider/model 的逐代理模型路由
- 日志式 resume 与 git worktree 隔离，逐代理 token/成本计量
- /workflows TUI 面板与 list/status/pause/resume/stop 运行控制

## 适用场景

- 对整个代码库做路由鉴权缺失等大范围审计
- 多视角代码评审与大型重构的并行分发
- 需要来源核查的深度研究任务
- 中断后按日志复用已完成子代理结果继续跑

## 场景标签

`多智能体` `编码 Agent` `代码审查` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L11: Turn one request into a JavaScript orchestration script that fans work out across isolated subagents, routes each t
> L37: 1. **Orchestrate** — Pi writes a deterministic JavaScript workflow with `agent()`, `parallel()`, `pipeline()`, and 
> L53: - **Per-agent model routing** — use `small`, `medium`, or `big` tiers, or choose an exact provider/model and thinki

## 星数曲线

```mermaid
xychart-beta
    title "QuintinShaw/pi-dynamic-workflows 星数(近 22 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 593 --> 624
    line [596, 597, 595, 596, 602, 604, 605, 606, 605, 608, 611, 612, 611, 612, 615, 619, 621, 622, 621, 620, 621, 621]
```

2026-11-19 596 → 2026-12-18 621（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `24bbc2eaf99c` · [字段定义](../../DATASET.md)*
