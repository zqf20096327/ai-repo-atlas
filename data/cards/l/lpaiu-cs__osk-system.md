# lpaiu-cs/osk-system

⭐ 166 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护 · 中文 README

**为 AI agent 提供本地 Markdown 记忆系统，带来源与 Git/Obsidian 兼容**

基于 MCP 的 agent 记忆系统：通过 hooks 捕获会话，由后台 fork 会话按宪章规则提炼、组织为带来源与 derived-from 链接的 Markdown 笔记，存为本地知识库，兼容 Obsidian 图谱与 Git 历史。支持 Claude Code、Codex CLI、Antigravity、Kiro 等环境的自动或会话内回顾；检索默认用本地 BM25 索引，可接 Ollama 与 bge-m3 做语义检索。需 Python 3.11+ 与 Git，提供安装 ZIP，MIT 许可。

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

- 会话经 capture→distill→connect→recall→revisit 流程沉淀为带来源的链接笔记
- 三个知识空间（Scope/Domain/Person）与 _governance/ 宪章规则文档
- derived-from 溯源：源笔记变更时自动标记依赖决策待复审
- 每九条回答触发后台 fork 会话自动回顾（支持环境）

## 适用场景

- 让多个 agent 共享同一本地知识库并跨会话延续记忆
- 对 AI 协作产出的决策与结论做来源审计与复审
- 在 Obsidian 中浏览 agent 积累的项目知识图谱

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A local Markdown memory for your agents. Conversations become linked notes with sources, ready for the next time yo
> L84: 1. **Capture** — Hooks record the location and hash of each exchange. The full transcript stays in the original app
> L152: OSK requires Python 3.11 or later and Git. Search uses a local BM25 index by default. You can add semantic search 

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 7 点)"
    x-axis ["2026-11-15", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-22"]
    y-axis "stars" 66 --> 175
    line [76, 75, 76, 163, 165, 166, 166]
```

2026-11-15 76 → 2026-12-22 166（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f8ab91992a0d` · [字段定义](../../DATASET.md)*
