# nanafy/memhole

⭐ 94 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/nanafy/memhole) · [官网](https://memhole.dev) · 个人维护

**为编码 agent 提供本地聊天记录记忆索引的插件/MCP 服务**

memhole 在本地索引 Claude Code、Codex、Antigravity、pi、opencode 等编码 agent 的原始对话（非 LLM 摘要），通过 MCP 服务器和 hooks 让 agent 在新会话中检索历史：按语义与关键词混合搜索、保留日期与决策顺序、过滤工具输出噪音、将重复请求沉淀为规则/技能，还可扩展索引笔记与 PDF。索引数据留在本机，无账号无 API key；多个 agent 共享同一本地数据库。通过插件市场或 npm 安装，需 Node 22+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地索引原始对话而非摘要，检索结果附日期与上下文
- 多 agent 共享同一记忆：一个 agent 修复、另一个可查询
- 混合搜索 + 决策时序检查，避免新问题覆盖旧决定
- 自建同步服务器可跨机器同步聊天索引

## 适用场景

- 隔了一段时间回来，让 agent 回忆上次做到哪、失败原因
- 在 Codex 里修的 bug，到 Claude Code 里问修复方式
- 长对话被压缩摘要后，找回被丢掉的检索结果
- 把反复口头交代的要求固化为规则/技能

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12:  If you switch from Claude Code to Codex, or open a new chat the next day, your agent starts from scratch. You end 
> L29: The first start takes a few minutes while it downloads the local models. After that, it indexes all the chats you a
> L83:     "memhole": { "command": "memhole", "args": ["mcp"] }

## 星数曲线

```mermaid
xychart-beta
    title "nanafy/memhole 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 95
    line [4, 18, 35, 40, 66, 74, 79, 87]
```

2026-12-10 4 → 2026-12-18 87（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9f4939553bb9` · [字段定义](../../DATASET.md)*
