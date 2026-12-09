# vincemakes/kiso

⭐ 99 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**持久化 agent 运行框架：崩溃后可恢复的编码 agent**

一个约 2,200 行 TypeScript 内核构成的持久化 agent harness，其上建有终端与浏览器两种形态的编码 agent。核心机制包括：事件溯源的持久会话存储（JSONL 日志），崩溃或 kill -9 后 kiso resume 从已提交前缀续跑；四种审批模式与 deny>allow>ask 规则链；后台任务管理；上下文过半时按阶段压缩摘要；内置 MCP、skills、subagents 等五个 .mjs 扩展。同时作为库（kiso-runtime/kiso-core）供开发者自建 agent。支持 macOS 与 Linux，需 Node ≥ 22，Windows 暂不支持。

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

- 事件溯源的持久会话：崩溃或 kill -9 后 kiso resume 续跑，未知结果的副作用交人工裁决
- 四种审批模式与 deny>allow>ask 规则链，不可恢复的破坏性命令一律拒绝
- 终端与浏览器同一 agent：kiso web 为本地 web 应用，支持会话间互发消息（预览）
- 2,200 行上限的可检视内核，49 个 ADR 记录设计决策，附基准对比

## 适用场景

- 在终端里跑长任务编码 agent，崩溃后从中断处继续
- 在 DeepSeek、Claude、GPT 或任意 OpenAI 兼容网关间切换模型
- 用自己的库构建带持久会话存储的 agent

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev
> L126: The agent is built on `@vincemakes/kiso-runtime`: a durable, append-only session store, an agent factory and a typ

## 星数曲线

```mermaid
xychart-beta
    title "vincemakes/kiso 星数(近 8 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-25", "2026-12-04", "2026-12-09"]
    y-axis "stars" 90 --> 100
    line [91, 93, 95, 96, 97, 98, 99, 99]
```

2026-11-10 91 → 2026-12-09 99（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4edd4ca798ba` · [字段定义](../../DATASET.md)*
