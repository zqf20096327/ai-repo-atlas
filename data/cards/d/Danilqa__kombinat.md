# Danilqa/kombinat

⭐ 23 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Danilqa/kombinat) · [官网](https://kombinat.tech) · 个人维护

**给开发者：从仓库 markdown 文件定时/ webhook 运行 AI agent 例程**

Kombinat 是一个让 AI 编码 agent 按计划或 webhook 持续运行的守护进程工具：每个例程是仓库中的一个 markdown 文件，提交后即生效。支持 cron、定时或 Linear/GitHub 等 webhook 触发，可指定 Claude Code、Codex 或任意 CLI agent 运行在已有订阅账号上，不产生 API 账单。提供仪表盘与终端界面查看运行历史、token 消耗与收件箱，内置超时、预算、重试、等待用量限额、例程链与审批等守护机制。需 Node 24，仅支持 Mac 与 Linux，无云服务与数据库。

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

- 例程以 markdown 文件存在于 git，合并后 5 分钟内生效
- 支持 Claude Code、Codex 或任意 CLI agent，多订阅账号切换
- 例程链（startsAfter）、多 run 并行/串行、git worktree 隔离
- 超时、花费/ token 预算、重试与用量限额等待等守护机制

## 适用场景

- 夜间批量处理 issue、修复 bug 与 flaky 测试
- 定时监控生产环境并在网站变化时通知
- 自动化起草 release notes 与移除死代码
- 通过 webhook 在 Linear/GitHub 事件发生时启动 agent

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: > 🏃‍♀️ Run AI agents on a schedule or webhook, from markdown files in your repo. On your Mac or Linux machine, with 
> L11: - **Any agent.** Claude Code, Codex or any other CLI.
> L88: A small daemon starts the agents of due routines, serves the dashboard and keeps the run history. See How it works.

## 星数曲线

```mermaid
xychart-beta
    title "Danilqa/kombinat 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-20"]
    y-axis "stars" 16 --> 24
    line [17, 18, 19, 20, 21, 22, 23, 23]
```

2026-11-21 17 → 2026-12-20 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4f76e0bcd87a` · [字段定义](../../DATASET.md)*
