# lpaiu-cs/osk-system

⭐ 169 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护 · 中文 README

**给 AI agent 的本地 Markdown 溯源记忆系统，兼容 Obsidian 与 Git**

基于 MCP 的 agent 记忆系统：通过 hooks 捕获对话位置与哈希，由后台 fork 会话按宪法规则审阅对话，提炼为带来源的 Markdown 笔记（含 derived-from 决策溯源链接），存入本地知识库并按 Scope/Domain/Person 三个空间组织；源笔记变更时标记依赖它的决策待复核。检索默认用本地 BM25 索引，可用 Ollama + bge-m3 加语义搜索。支持 Claude Code、Codex CLI、Antigravity、Kiro、OpenCode 等 agent，按环境分 A/B/C 评级。需 Python 3.11+ 与 Git，公开测试版，作者主要在 Windows 11 上日常使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- hooks 捕获对话，后台 fork 每 9 条回答审阅提炼一次
- derived-from 链接实现决策溯源，源变更时标记复核
- 宪法/章程等治理文档规范笔记的写入与拆分规则
- 本地 Markdown 存储，兼容 Obsidian 图谱与 Git 历史

## 适用场景

- 让多个 agent 共享同一项目决策记忆及其原因
- 关键依赖信息变更后回溯哪些决策需要重新评估
- 用 Obsidian 浏览和编辑 agent 沉淀的项目知识库

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Model Context Protocol
> L44: So I started `osk-system` with a constitution. It sets out **what to keep and what to discard, when to split topics
> L139: OSK counts each conversation separately. Short chats do not add up to nine answers. A review may find nothing wort

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 66 --> 178
    line [76, 75, 76, 163, 165, 166, 165, 169, 169]
```

2026-11-24 76 → 2027-01-01 169（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4ae9ba1bc45f` · [字段定义](../../DATASET.md)*
