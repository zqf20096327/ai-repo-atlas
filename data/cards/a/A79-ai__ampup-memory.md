# A79-ai/ampup-memory

⭐ 78 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/A79-ai/ampup-memory) · [官网](https://www.ampup.ai/) · 组织维护

**给 AI agent 提供自托管长期记忆：从过往运行学习建议**

面向 AI agent 与应用的开源长期记忆组件：跨会话记住用户、检索团队知识，并从过往运行结果中学习建议（advice）供下次任务使用。事实条目带来源引用与来源级读取权限；存储为自有 S3、Snowflake、Databricks、Google Cloud 中的 Apache Iceberg 表或本机文件。提供 Python/TypeScript 客户端、HTTP API、MCP、Web UI（Studio）。无需打分标注即可学习：发送会话记录，由模型判断结果或由 judge 模型读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从过往运行结果学习建议，任务开始时提供给 agent
- 存储于自有桶中的 Apache Iceberg 表或本机 `serve --local`
- 每条事实引用来源并执行来源级读取权限
- 提供 Python、TypeScript、HTTP API、MCP 接入与 Studio Web UI

## 适用场景

- 让 agent 在重复性任务中利用过往运行经验
- 为聊天应用保存跨会话的用户级记忆
- 要求记忆数据留在自己云存储中的团队
- 索引并复盘 Claude Code 历史会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: AmpUp Memory is open-source long-term memory for AI agents and apps. It remembers each user across sessions, search
> L74: - **Storage you own.** Everything is kept as Apache Iceberg tables, in a catalog and bucket you run, or on your
> L142: **Agent frameworks.** An adapter recalls before the agent answers, gives it `search_memory` and `remember_memory`

## 星数曲线

```mermaid
xychart-beta
    title "A79-ai/ampup-memory 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 85
    line [4, 8, 13, 28, 30, 38, 44, 48, 52, 53, 61, 67, 69, 70, 71, 72, 74, 75, 78]
```

2026-12-01 4 → 2026-12-30 78（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `3dbebc80e59a` · [字段定义](../../DATASET.md)*
