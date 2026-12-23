# MuseLinn/pi-muselinn-harness

⭐ 19 · TypeScript · MIT · 推送 2026-11-03 · [GitHub](https://github.com/MuseLinn/pi-muselinn-harness) · [官网](https://muselinn.github.io/pi-muselinn-harness/) · 个人维护 · 中文 README

**为 Pi 编码 agent 提供并行子代理与执行控制的编排扩展**

以 Pi coding agent 扩展包形式分发，通过 `pi install` 一键安装后为现有 pi 会话追加编排能力：并发子代理（Swarm，带并发上限与实时进度）、带预算与优先级队列的目标跟踪、执行前的计划审批模式、18 级工具权限策略链（含破坏性命令与敏感文件拦截）、工具边界处的暂停/转向、后台任务与 cron 调度、16 事件生命周期钩子、技能发现与 Kimi Code 风格的盒式 TUI。兼容 pi 0.81.x–0.83.x，要求 Node 24/26，支持 macOS、Ubuntu、Windows。无独立模型调用，模型由宿主 pi 配置提供。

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

- Swarm 并发子代理：worker pool 真实并发上限 + 30 分钟超时 + 后台运行
- 18 级权限策略链：破坏性命令检测、.env/id_rsa 等敏感文件拦截、会话级审批指纹
- Plan 模式：LLM 先写计划，审批后才执行，仅封锁计划文件外的写/编辑
- 16 事件 Hooks 引擎 + 项目/用户双作用域技能发现与声明式资源包加载

## 适用场景

- 在大任务上让多个子代理并行探查代码库并汇总结果
- 执行前对 agent 的计划进行人工审批
- 拦截危险命令（rm -rf、git push --force 等）与敏感文件访问
- 用后台任务与 cron 定时调度 agent 提示词

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: # pi-muselinn-harness: parallel agents and execution controls for pi
> L3: Add concurrent subagents, goal budgets, plan review, and tool permissions to the Pi coding agent in one install.
> L61: Compatible with pi 0.81.x–0.83.x on macOS, Ubuntu, and Windows · Node 24/26 · CI matrix: macOS + Ubuntu + Windows.

## 星数曲线

```mermaid
xychart-beta
    title "MuseLinn/pi-muselinn-harness 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-24 19 → 2026-12-23 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `30560f151fa3` · [字段定义](../../DATASET.md)*
