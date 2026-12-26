# vincemakes/kiso

⭐ 100 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**给开发者的持久化 agent 框架：崩溃后可续跑的编码 agent**

一个以 TypeScript 编写的持久化 agent harness：内核限制在 2,200 行，其上构建了终端与浏览器两端的编码 agent。会话以 JSONL 追加日志存储，进程崩溃或被 kill -9 后可用 kiso resume 从已提交前缀续跑，结果未知的副作用交由人工确认而非重放。支持多模型接入（含 ChatGPT 订阅登录与任意 OpenAI 兼容网关）、上下文压缩、项目记忆笔记、后台任务与四级审批模式，并提供 SDK 供自行构建 agent。仅支持 macOS 与 Linux，暂不支持 Windows。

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

- 会话持久化：崩溃/kill -9 后 kiso resume 从已提交前缀继续
- 终端与浏览器共用同一 agent，会话可在两端移交
- 接入 DeepSeek/Claude/GPT/ChatGPT 订阅或任意 OpenAI 兼容端点
- 内核限制 2,200 行，53 条 ADR 记录设计决策，JSONL 日志可读

## 适用场景

- 终端里跑长任务编码 agent，崩溃后不丢进度
- 在浏览器或手机上接管/继续终端里开的会话
- 基于其 SDK 自行构建带持久会话的 agent

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L6: A TypeScript kernel capped at 2,200 lines, and a coding agent built on it.
> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev
> L142: The agent is built on `@vincemakes/kiso-runtime`: a durable, append-only session store, an agent factory and a typ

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5bf5d3e7fc7b` · [字段定义](../../DATASET.md)*
