# vincemakes/kiso

⭐ 99 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**崩溃可恢复的持久化 agent 运行框架，含终端与浏览器编码 agent**

kiso 是一个持久化 agent 框架：会话以 JSONL 日志与事件溯源方式存储，崩溃或 kill -9 后可从已提交前缀恢复，未知结果的副作用交由人工确认而非重复执行。提供终端 TUI 与本地浏览器端（kiso web）两种形态，支持上下文压缩、项目记忆笔记、后台任务、分级审批模式与 .mjs 扩展（内置 MCP/skills/subagents 等）。同时作为 TypeScript 库暴露会话存储、agent 工厂与类型化事件流供自建 agent。限制：仅支持 macOS/Linux，不支持 Windows，远程访问默认关闭。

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

- 崩溃/kill -9 后从持久化已提交前缀恢复会话，未知副作用交人工确认
- 同一 agent 支持终端 TUI 与本地浏览器（kiso web），会话可跨终端/手机/浏览器接续（预览功能）
- 审批模式链（default/accept-edits/plan/full-access）与不可恢复路径的强制拒绝
- 2,200 行 TypeScript 内核、52 篇 ADR、每次发布做配对基准测试

## 适用场景

- 在终端用多个模型（DeepSeek/Claude/GPT）跑长时间编码任务，中断后继续
- 通过浏览器或手机跟进、批准或停止正在运行的 agent 任务
- 作为库自建需要持久会话与事件流的 agent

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
    x-axis ["2026-11-19", "2026-11-25", "2026-12-04", "2026-12-18"]
    y-axis "stars" 96 --> 100
    line [97, 98, 99, 99]
```

2026-11-19 97 → 2026-12-18 99（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fb3c38ea7248` · [字段定义](../../DATASET.md)*
