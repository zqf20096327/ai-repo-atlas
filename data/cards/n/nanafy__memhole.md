# nanafy/memhole

⭐ 87 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/nanafy/memhole) · [官网](https://memhole.dev) · 个人维护

**为编码 agent 提供本地化聊天记忆索引与跨工具检索**

memhole 是一个编码 agent 的本地记忆层：将用户与 Claude Code、Codex、Antigravity、pi、opencode 等工具的原始对话在本地索引（非 LLM 摘要），任何接入的 agent 可通过 MCP 搜索同一数据库。机制包括混合检索（语义+关键词）、按时间戳排列决策、会话开场时间线、重复提问转为规则/技能，并自报 LongMemEval-S 基准成绩。安装需 Node 22+，首次启动下载本地模型，本地运行无需账号与 API key。许可为个人/小公司/学校/慈善免费，大公司另有条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地索引原始对话（非 LLM 摘要），检索结果带日期与原文
- 多个编码 agent 与 MCP 客户端共享同一本地记忆库
- 混合检索：按含义与精确关键词同时匹配
- 自托管 sync server 可跨机器同步聊天记录

## 适用场景

- 隔了一周回来让 agent 接续上次进度
- 在 Codex 里修的 bug 到 Claude Code 里提问
- 新会话丢失上下文时找回被摘要丢弃的搜索结果
- 把反复口头要求沉淀为规则或技能

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14:  memhole indexes your chats locally as the original conversations, not LLM-written summaries. When a summary drops 
> L167: 2. **Works across all your agents.** Claude Code's files only have Claude Code chats in them. memhole indexes
> L169:  about it in Claude Code. Any MCP client can search it too. Agents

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `81b88dbe0a20` · [字段定义](../../DATASET.md)*
