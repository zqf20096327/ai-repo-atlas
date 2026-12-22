# vincemakes/kiso

⭐ 99 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护

**给开发者的持久化 agent 框架：崩溃可恢复的终端/浏览器编码代理**

kiso 是一个以 TypeScript 编写的持久化 agent harness：内核限制在 2,200 行，采用事件溯源方式将会话保存为 JSONL 日志，进程崩溃或 kill -9 后可用 kiso resume 从已提交前缀继续，未知结果的副作用交由人工确认而非静默重试。在内核之上提供终端 TUI 与本地浏览器两种界面，支持审批模式（default/accept-edits/plan/full-access）、后台任务、项目记忆笔记、上下文自动压缩（上限 400K）。同时作为库发布（@vincemakes/kiso-runtime），供开发者自行构建 agent。当前仅支持 macOS 与 Linux，Node ≥ 22。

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

- 崩溃/kill -9 后从持久化已提交前缀恢复会话，未知结果命令转交人工确认
- 每个会话为可读的 JSONL 日志，每轮记录输入、输出、缓存命中与速度
- 四档审批模式叠加 deny>allow>ask 规则链，不可恢复的破坏性命令一律拒绝
- 内核上限 2,200 行，含 52 条 ADR 设计记录，发布为 SDK 供自行构建 agent

## 适用场景

- 在终端里运行可崩溃恢复的编码代理执行长任务
- 用 SDK 的 session store、agent factory 与事件流自建 agent
- 在手机或浏览器上继续终端里未完成的会话并处理审批

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: A TypeScript kernel capped at 2,200 lines, and a coding agent built on it.
> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev
> L142: The agent is built on `@vincemakes/kiso-runtime`: a durable, append-only session store, an agent factory and a typ

## 星数曲线

```mermaid
xychart-beta
    title "vincemakes/kiso 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-04", "2026-12-22"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 99]
```

2026-11-23 97 → 2026-12-22 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `f3dc4fe5c881` · [字段定义](../../DATASET.md)*
