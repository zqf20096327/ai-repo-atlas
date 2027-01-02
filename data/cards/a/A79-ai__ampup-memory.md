# A79-ai/ampup-memory

⭐ 82 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/A79-ai/ampup-memory) · [官网](https://www.ampup.ai/) · 组织维护

**给 AI agent 加跨会话长期记忆，数据存在你自己的存储里**

开源的 agent 长期记忆库：把笔记、文档、会话转为可检索的事实片段，每条事实引用来源并按来源执行读取权限；从历史运行结果中提炼 advice note，在下次任务开始时提供给 agent。存储为 Apache Iceberg 表，落在用户自己的 S3、Snowflake、Databricks、Google Cloud 或本机目录。提供 Python/TypeScript 客户端、HTTP API、MCP 入口及 web UI（Studio）。限制：macOS 或 glibc 2.39+ Linux；无模型配置时按关键词排序、不学习 advice。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 事实级来源引用与来源级读取权限
- 从成功运行中学习 advice 并在下个会话注入
- 存储为用户自有目录/云中的 Apache Iceberg 表
- 支持 MCP、Claude Code 插件、多 agent 框架适配器

## 适用场景

- 让编码 agent 复用过去会话中踩过的坑与有效步骤
- 为聊天应用的用户提供跨会话记忆且按用户隔离
- 团队共享记忆且控制每人能读到哪些事实

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: AmpUp Memory is open-source long-term memory for AI agents and apps. It remembers each user across sessions, search
> L147: **Agent frameworks.** An adapter recalls before the agent answers, gives it `search_memory` and `remember_memory`
> L79: - **Storage you own.** Everything is kept as Apache Iceberg tables, in a catalog and bucket you run, or on your

## 星数曲线

```mermaid
xychart-beta
    title "A79-ai/ampup-memory 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 89
    line [4, 8, 13, 28, 30, 38, 44, 48, 52, 53, 61, 67, 69, 70, 71, 72, 74, 75, 78, 80, 82, 82]
```

2026-12-04 4 → 2027-01-02 82（+78）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `8042080e8903` · [字段定义](../../DATASET.md)*
