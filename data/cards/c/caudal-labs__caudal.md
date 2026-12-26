# caudal-labs/caudal

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/caudal-labs/caudal) · 组织维护

**给 AI agent 的时间衰减记忆库：告诉它现在什么重要**

以 Python 库（嵌入式 SQLite）或 HTTP 服务器（PostgreSQL 事件日志+快照）两种形态运行，同一引擎、相同分数。工作方式：agent 发送带强度的实体事件，每条边的分数随提及增长、随半衰期衰减；回答前查询 /focus、/next 或 /pathways 获取当前应放入提示词的实体，支持按空间设置半衰期与 attention 调制（降权/加权不删历史）。基准测试在 300 段换话题对话上对比了末尾窗口、BM25 与全量上下文。提供 MCP server 与 Claude Code 插件。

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

- 分数随提及增长、按半衰期衰减，旧话题自动淡出无需删除
- 嵌入式 SQLite 与 Docker 服务器两种形态，引擎一致性有共享测试用例
- /focus、/next、/pathways 三种查询与 attention 调制 API
- MCP server 提供 remember/what_matters/recall/forget/paths 五个工具

## 适用场景

- 用户在对话中换话题后回指"之前那个"时帮 agent 找回所指
- 为 coding agent 维护跨多轮的工作会话焦点
- 多服务/多语言环境下通过 HTTP 服务器共享会话记忆
- 给 Claude Code 或 Cursor 等 MCP 客户端挂载记忆工具

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L16: Caudal runs inside your app or agent as a Python library, or next to it as a server. The agent sends **events** ("t
> L226: **MCP server: Claude Code, Claude Desktop, Cursor, VS Code and any MCP client.** Five tools, `remember`, `what_mat

## 星数曲线

```mermaid
xychart-beta
    title "caudal-labs/caudal 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-18 11 → 2026-12-26 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6697fcd7b937` · [字段定义](../../DATASET.md)*
