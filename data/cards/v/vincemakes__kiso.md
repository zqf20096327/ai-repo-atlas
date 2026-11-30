# vincemakes/kiso

⭐ 98 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**崩溃后可恢复的持久化 agent 框架与终端/浏览器编码 agent**

以 2,200 行 TypeScript 内核为底座的持久化 agent 框架：会话以 JSONL 日志落盘，崩溃或 kill -9 后 kiso resume 从已提交前缀继续，结果未知的副作用交人工裁决；支持后台任务、四种审批模式与持久化的免询问规则、会话互发消息（预览）。终端版与浏览器版（kiso web，仅 macOS/Linux）基于同一内核，另提供 SDK 供自建 agent。需要 Node ≥ 22，暂不支持 Windows 与离机云端运行。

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

- kill -9/崩溃后 kiso resume 从持久化已提交前缀继续会话
- deny > allow > ask 审批链与持久化规则，任何模式下拦截不可恢复的破坏性命令
- npm 一键安装，含终端 TUI 与本机浏览器版两种前端
- 内核上限 2,200 行、49 个 ADR、每版本基准测试

## 适用场景

- 长时间编码任务中途中断后从断点恢复会话
- 以不同审批等级控制 agent 的文件编辑与 shell 执行
- 在浏览器中查看每个运行的改动、文件与后台任务
- 用 kiso-runtime SDK 构建自己的持久化 agent

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: A TypeScript kernel capped at 2,200 lines, and a coding agent built on it.
> L19: - **Your tasks are long, and things die.** A crash, a `kill -9`, a closed laptop: `kiso resume` continues from what
> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev

## 星数曲线

```mermaid
xychart-beta
    title "vincemakes/kiso 星数(近 14 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-25", "2026-11-30"]
    y-axis "stars" 76 --> 100
    line [80, 81, 82, 83, 84, 78, 88, 91, 93, 95, 96, 97, 98, 98]
```

2026-10-28 80 → 2026-11-30 98（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d8f39bea691d` · [字段定义](../../DATASET.md)*
