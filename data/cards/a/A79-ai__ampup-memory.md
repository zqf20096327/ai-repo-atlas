# A79-ai/ampup-memory

⭐ 72 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/A79-ai/ampup-memory) · [官网](https://www.ampup.ai/) · 组织维护

**给 AI agent 提供跨会话长期记忆的开源服务**

面向 AI agent 与应用的开源长期记忆系统：跨会话记住每个用户、检索团队知识，并从成功的过往运行中学习出建议（advice），在下次同类任务前注入。事实性记忆引用来源并执行来源级读权限；数据以 Apache Iceberg 表存于用户自己的桶或本地。提供 Python/TypeScript 客户端、HTTP API、MCP 接口与 Claude Code 插件，附 Web UI（Studio）。无模型时仅按关键词排序，语义检索与建议学习需配置模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从过往成功运行中学习 advice，任务开始前通过 get_advice 提供给 agent
- 每条事实引用来源并强制来源级读权限
- 存储为用户自有的 Apache Iceberg 表，支持 serve --local 本地运行
- 提供 LlamaIndex、LangChain/LangGraph、OpenAI Agents SDK、Claude Agent SDK 等适配器

## 适用场景

- 让编码 agent（如 Claude Code）从过往会话学习、避免重复走错路
- 为聊天应用增加按用户隔离的跨会话记忆
- 需要答案引用出处并按权限控制的团队知识检索
- 在自有 Iceberg 桶中保存 agent 记忆数据

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: AmpUp Memory is open-source long-term memory for AI agents and apps. It remembers each user across sessions, search
> L138: **Agent frameworks.** An adapter recalls before the agent answers, gives it `search_memory` and `remember_memory`
> L69: - **Storage you own.** Everything is kept as Apache Iceberg tables, in a catalog and bucket you run, or on your

## 星数曲线

```mermaid
xychart-beta
    title "A79-ai/ampup-memory 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 78
    line [4, 8, 13, 28, 30, 38, 44, 48, 52, 53, 61, 67, 69, 70, 71, 72]
```

2026-11-27 4 → 2026-12-26 72（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `89a55572e0d2` · [字段定义](../../DATASET.md)*
