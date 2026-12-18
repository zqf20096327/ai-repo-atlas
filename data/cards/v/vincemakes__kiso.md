# vincemakes/kiso

⭐ 99 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/vincemakes/kiso) · [官网](https://kiso.work) · 个人维护 · 中文 README

**可崩溃恢复的终端/浏览器编码 agent 框架**

以 2,200 行 TypeScript 内核为底的 durable agent harness：会话以 JSONL 追加日志持久化，崩溃或 kill -9 后 `kiso resume` 从已提交前缀继续，未知结果的副作用交由人工确认而非重复执行。内置终端编码 agent 与本地浏览器版 kiso web，支持后台任务、四种审批模式、上下文压缩、项目记忆笔记与 .mjs 扩展（内置 MCP、skills、subagents 等）。要求 Node ≥ 22，仅支持 macOS 与 Linux，不支持 Windows。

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

- 崩溃后从 durable committed prefix 恢复会话，JSONL 日志可读
- 终端与浏览器共用同一 agent，会话可在两端交接
- 内置 MCP、skills、subagents 等五个 .mjs 扩展
- SDK 形式提供 durable session store、agent factory 与类型化事件流

## 适用场景

- 长任务中途崩溃或合上笔记本后继续编码会话
- 在 DeepSeek/Claude/GPT 等模型间切换完成终端编码任务
- 基于内核库自建带持久化与审批机制的 agent

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### A durable agent harness that picks up where it left off.
> L21: - **You build agents yourself.** The harness is a library: a durable session store, an agent factory and a typed ev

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d9e1cb8917d2` · [字段定义](../../DATASET.md)*
