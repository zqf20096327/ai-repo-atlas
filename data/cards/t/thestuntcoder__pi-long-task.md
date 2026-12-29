# thestuntcoder/pi-long-task

⭐ 12 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/thestuntcoder/pi-long-task) · [官网](https://www.npmjs.com/package/pi-long-task) · 个人维护

**Pi 编码 agent 的长任务编排扩展：拆分 TODO 并分派子会话执行**

面向 Pi 编码 agent 的扩展包，将大型编码请求拆解为结构化 TODO 计划，逐项分派到隔离的 worker 会话执行，并提供 Pi TUI 实时进度侧边栏、失败重试、运行中引导修订、执行产物（TODO.md/TASK_RESULT.md）留存与可选的按任务 git 提交。面向需要一次性委托重构、补测试、完整功能开发等长任务的 Pi 用户。要求 Node.js >= 22.19，通过 pi install 安装，支持自然语言或显式工具调用触发。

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

- 大任务拆为 TODO 计划，逐项分派到有界的 worker 会话执行
- Pi TUI 实时侧边栏展示任务时间线、子任务与 worker 花费
- 失败任务带上下文重试，支持运行中用自然语言引导修订计划
- 运行产物写入 tmp/pi-long-task/<run-id>/，可选按任务增量 git 提交

## 适用场景

- 把重构、补测试、完整功能开发委托为一次长任务自动推进
- 按任务增量提交，便于逐块 review 变更
- 网络中断后暂停并恢复被中断的协调阶段
- 运行中追加要求（如补充无障碍审查）而不重启任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Pi Long Task** is a long-running task runner and subagent orchestrator for the Pi coding agent. It is a Pi extensi
> L9: If you are looking for a way to run long-running, multi-step, autonomous coding tasks with Pi — refactors, test cove

## 星数曲线

```mermaid
xychart-beta
    title "thestuntcoder/pi-long-task 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-27", "2026-12-29"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-16 10 → 2026-12-29 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c0cf5bbc6c67` · [字段定义](../../DATASET.md)*
