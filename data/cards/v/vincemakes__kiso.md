# vincemakes/kiso

⭐ 99 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护

**面向开发者的持久化 agent 运行框架与终端编码 agent**

kiso 是一个持久化 agent 框架：会话以 JSONL 日志存储，崩溃或 kill -9 后可通过 kiso resume 从已提交前缀继续，副作用结果未知时转交人工处理。核心是一个上限 2,200 行的 TypeScript 内核（@vincemakes/kiso-runtime：持久会话存储、agent 工厂、类型化事件流），其上构建了终端与浏览器（kiso web）两个编码 agent，支持后台任务、四级审批模式、MCP/skills/subagents 等扩展，可接入多个模型提供商。要求 Node ≥ 22，仅支持 macOS 与 Linux。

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

- 会话持久化：崩溃后从已提交前缀恢复，未知结果的副作用交由人工确认
- 2,200 行 TypeScript 内核，49 个 ADR 记录设计决策
- 终端与浏览器（kiso web）同一 agent，支持 Work 间消息通信（preview）
- 四级审批模式与 deny>allow>ask 规则链，破坏性命令硬性拒绝

## 适用场景

- 运行长任务编码 agent，崩溃后无需重跑已完成部分
- 在 DeepSeek/Claude/GPT 及自定义网关间切换模型
- 以库形式（SDK）自行构建持久化 agent
- 在浏览器界面查看每次运行变更、文件与后台任务状态

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### A durable agent harness that picks up where it left off.
> L6: A TypeScript kernel capped at 2,200 lines, and a coding agent built on it.
> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev
> L126: The agent is built on `@vincemakes/kiso-runtime`: a durable, append-only session store, an agent factory and a typ

## 星数曲线

```mermaid
xychart-beta
    title "vincemakes/kiso 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-25", "2026-12-04", "2026-12-05"]
    y-axis "stars" 76 --> 101
    line [84, 78, 88, 91, 93, 95, 96, 97, 98, 99, 99]
```

2026-11-02 84 → 2026-12-05 99（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9828d675ee8d` · [字段定义](../../DATASET.md)*
