# lpaiu-cs/osk-system

⭐ 166 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护 · 中文 README

**给 AI agent 提供基于本地 Markdown 文件的溯源记忆库**

osk-system 是一个面向 AI agent 的本地记忆系统：通过 hooks 捕获对话，由 agent 在后台分叉会话中审阅并提炼成带来源、链接与治理元数据的 Markdown 笔记，存储格式兼容 Obsidian 与 Git，检索默认用本地 BM25 索引。知识按 Scope/Domain/Person 三个空间组织，笔记记录 author/drafter 并支持保护文件夹与变更回滚。要求 Python 3.11 与 Git；自动捕获依赖各应用配置 hooks，Gemini/ChatGPT 网页端等不支持自动捕获。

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

- 对话经捕获、审阅、连接、召回、复核五步沉淀为带来源的链接笔记
- 本地 Markdown 存储，兼容 Obsidian 与 Git，可选私有远程同步
- _governance/ 下的宪法与细则约束 agent 的笔记写入与主题拆分
- 后台分叉审阅复用父 KV 缓存，按环境分级 A/B/C

## 适用场景

- 让 Claude Code、Codex CLI 等 agent 在项目间保留带出处的决策记录
- 源笔记变更时标记受影响的旧决策供复核
- 用 Obsidian 图谱浏览跨项目积累的知识网络

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A local Markdown memory for your agents. Conversations become linked notes with sources, ready for the next time yo
> L143: OSK counts each conversation separately. Short chats do not add up to nine answers. A review may find nothing wort
> L155: OSK requires Python 3.11 or later and Git. Search uses a local BM25 index by default. You can add semantic search 

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 7 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-24"]
    y-axis "stars" 66 --> 175
    line [76, 75, 76, 163, 165, 166, 166]
```

2026-11-17 76 → 2026-12-24 166（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cd43e6bd3571` · [字段定义](../../DATASET.md)*
