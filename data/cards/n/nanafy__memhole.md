# nanafy/memhole

⭐ 106 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/nanafy/memhole) · [官网](https://memhole.dev) · 个人维护

**给编码 agent 提供本地会话记忆索引的工具：跨 agent 检索原始对话**

本地索引编码 agent（Claude Code、Codex、Antigravity、pi、opencode 等）的聊天记录，保留原始对话而非 LLM 摘要，通过 hooks 在每轮回复后自动索引，经 MCP server 供各客户端检索同一 SQLite 数据库。支持混合搜索（语义+关键词）、按日期排序的决策追溯、文件/PR 关联检索，并提供重复请求归纳为规则的功能。运行在本地，无账号、无 API key。README 含与 MemPalace 的基准对比数据。安装方式为 Claude/Codex 插件市场或 npm 全局安装，需 Node 22 以上。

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

- 本地索引原始对话（非 LLM 摘要），检索时返回带日期的原文
- 多个 agent 共享同一本地记忆库，经 MCP 暴露给通用客户端
- 深度搜索检查同一话题的后续消息，区分新旧决策
- 可附带检索笔记文件夹/Obsidian/PDF，支持自托管同步服务器

## 适用场景

- 隔一段时间回来继续项目时让 agent 回顾上次进度
- 在 Codex 里修的 bug 到 Claude Code 里追问修复过程
- 长对话被摘要后找回被丢掉的上下文
- 把反复提出的约定沉淀为规则或技能

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L14:  memhole indexes your chats locally as the original conversations, not LLM-written summaries. When a summary drops 
> L51: Restart `agy` after running this. It installs the MCP server, hooks, status line, and bundled skills. If `agy` asks
> L199: - **Runs locally.** The index stays on your machine with no account and no API key. Privacy

## 星数曲线

```mermaid
xychart-beta
    title "nanafy/memhole 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 0 --> 103
    line [4, 18, 35, 40, 66, 74, 79, 87, 94]
```

2026-12-10 4 → 2026-12-19 94（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `65d9b335bbe9` · [字段定义](../../DATASET.md)*
