# agentscope-ai/ReMe

⭐ 3,957 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/agentscope-ai/ReMe) · [官网](https://reme.agentscope.io/) · 组织维护 · 中文 README

**AI agent 的本地记忆管理工具包：Markdown 知识库+主动运行时**

面向 agent 的记忆管理套件：把对话与资源沉淀为带 frontmatter 和 wikilink 的 Markdown 记忆文件，支持 BM25 与可选嵌入检索、wikilink 扩展，索引可重建；Proactive Runtime 依据事件或 cron 调度任务并委托 Codex 等 agent 运行时执行。提供 CLI、HTTP、MCP、Python API 与 SKILL.md 集成路径，为 OpenClaw、DeepSeek Harness、Claude Code、Gemini CLI 等提供插件；前身为 MemoryScope。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆以普通 Markdown 文件存储，用户与 agent 可用常规工具查看编辑备份
- capture→index→consolidate→recall 生命周期，metadata 全部可重建
- BM25 检索 + 可选嵌入（默认关闭），行级片段与 wikilink 关系召回
- 同一工作区经插件/CLI/HTTP/MCP/Python API 供多个 agent 共享

## 适用场景

- 为个人助理或编码 agent 添加长期记忆召回与沉淀
- 跨多个 agent 运行时共享同一份本地知识库
- 按事件或定时任务让 agent 持续跟进并主动提醒

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L24: 🧠 ReMe turns conversations and resources into readable, editable, searchable, and interconnected Markdown memory. A
> L28: The **Proactive Runtime** uses that memory in ongoing tasks. It schedules work from new events or a cron expression
> L209: ReMe can run as a local memory service accessed through the CLI, HTTP API, or MCP server, or it can be embedded in

## 星数曲线

```mermaid
xychart-beta
    title "agentscope-ai/ReMe 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 3831 --> 3968
    line [3842, 3849, 3860, 3862, 3866, 3873, 3883, 3887, 3891, 3892, 3893, 3899, 3908, 3912, 3915, 3917, 3926, 3930, 3937, 3940, 3941, 3942, 3944, 3946, 3952, 3957]
```

2026-11-26 3,842 → 2026-12-25 3,957（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `39713f8472e6` · [字段定义](../../DATASET.md)*
