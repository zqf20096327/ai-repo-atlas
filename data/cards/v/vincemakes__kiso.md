# vincemakes/kiso

⭐ 100 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**持久化终端编码 agent 运行框架，崩溃可恢复**

kiso 是一个用 TypeScript 编写的持久化 agent harness：内核限定在 2,200 行以内，其上构建了终端与浏览器两个编码 agent。核心机制为事件溯源式的持久会话存储（JSONL 日志），崩溃或 kill -9 后可从已提交前缀恢复，副作用结果未知的命令交由用户裁决而非静默重跑；支持四种审批模式、后台任务、上下文自动压缩、项目记忆笔记与 .mjs 扩展（内置 MCP、skills、subagents 等）。以 npm 全局包分发，支持 macOS 与 Linux，Windows 尚不支持。面向自行构建 agent 的开发者与在终端使用编码 agent 的用户。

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

- 事件溯源持久会话：崩溃或 kill -9 后 kiso resume 从已提交前缀恢复
- 终端与浏览器（kiso web）同一 agent，会话可在两侧接续
- 四种审批模式与 deny>allow>ask 规则链，内置破坏性命令拒绝
- harness 以库形式提供：会话存储、agent 工厂与类型化事件流

## 适用场景

- 长时间运行的编码任务在崩溃后从中断处继续
- 在不同模型（DeepSeek/Claude/GPT/兼容端点）之间切换运行 agent
- 通过浏览器或手机远程跟进本机 agent 的运行与审批
- 基于 kiso-runtime 库自行构建带持久会话的 agent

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
    x-axis ["2026-12-01", "2026-12-04", "2026-12-26", "2026-12-30"]
    y-axis "stars" 97 --> 101
    line [98, 99, 100, 100]
```

2026-12-01 98 → 2026-12-30 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `0bf5d1c07355` · [字段定义](../../DATASET.md)*
