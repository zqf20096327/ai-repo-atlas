# vincemakes/kiso

⭐ 100 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**崩溃可恢复的持久化 agent 运行框架与终端/浏览器编码 agent**

一个以 TypeScript 编写、核心限定 2,200 行的持久化 agent 框架（kiso-runtime），其上构建了一个终端与浏览器编码 agent。机制包括：会话以 JSONL 日志持久存储，`kiso resume` 从已提交前缀恢复崩溃或 kill -9 后的会话，未知结果的副作用交由人工确认而非重复执行；支持后台任务、持久化审批规则（deny>allow>ask 链）、上下文自动压缩、按仓库的记忆笔记，以及会话在终端/浏览器/手机间移交。限制：仅支持 macOS 与 Linux，不支持 Windows；kiso web 的主机进程须持续运行。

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

- 崩溃/kill -9 后从持久化前缀恢复会话，未知结果交人工确认
- 同一 agent 覆盖终端与浏览器（kiso web），会话可在多端移交
- 持久化审批模式链（default/accept-edits/plan/full-access）与危险命令硬拒绝
- 作为库使用：持久会话存储、agent 工厂与类型化事件流，内置 MCP/skills/subagents 等扩展

## 适用场景

- 长时编码任务中崩溃或合上笔记本后从中断处继续
- 在终端与浏览器/手机间切换继续同一个会话并处理审批
- 让多个 Work 会话互发消息、派生子任务协作

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev
> L142: The agent is built on `@vincemakes/kiso-runtime`: a durable, append-only session store, an agent factory and a typ
> L23: If you want a cloud agent that works while your machine is off, or Windows today, kiso is not that yet.

## 星数曲线

```mermaid
xychart-beta
    title "vincemakes/kiso 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-26"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100]
```

2026-11-27 98 → 2026-12-26 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `13125e06273e` · [字段定义](../../DATASET.md)*
