# vincemakes/kiso

⭐ 100 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护

**终端与浏览器的持久化编码 Agent 框架**

kiso 是一个持久化 agent 框架与编码 Agent：核心是 2,200 行 TypeScript 内核，会话为可读 JSONL 日志，崩溃或 kill -9 后可从已提交前缀恢复，副作用结果未知的命令交人工确认而非重复执行。提供终端 TUI 与本地浏览器界面（kiso web）两种形态，支持后台任务、审批模式链、上下文自动压缩、项目记忆、会话互发消息，并以 SDK（agent 工厂、会话存储、类型化事件流）供自行构建 Agent。仅支持 macOS 与 Linux，需 Node ≥ 22，不支持 Windows。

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

- 崩溃或 kill -9 后 kiso resume 从持久化已提交前缀继续会话
- 终端与浏览器同一 Agent，会话可在两端无缝交接
- 四种审批模式（default/accept-edits/plan/full-access）与不可恢复路径硬拒绝
- 2,200 行上限的内核，57 个 ADR 与每次发布的基准测试

## 适用场景

- 在终端用可换模型的编码 Agent 完成改码、写测试、跑测试
- 长任务中途中断后从断点恢复而不重复执行副作用
- 自建 Agent 时复用其持久会话存储与事件流 SDK
- 通过手机或浏览器远程跟进与审批运行中的任务

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### A durable agent harness that picks up where it left off.
> L6: A TypeScript kernel capped at 2,200 lines, and a coding agent built on it.
> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev
> L142: The agent is built on `@vincemakes/kiso-runtime`: a durable, append-only session store, an agent factory and a typ

## 星数曲线

```mermaid
xychart-beta
    title "vincemakes/kiso 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-26", "2026-12-30"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100, 100]
```

2026-12-01 98 → 2026-12-30 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b90dbe5f692b` · [字段定义](../../DATASET.md)*
