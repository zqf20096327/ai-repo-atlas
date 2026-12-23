# lpaiu-cs/osk-system

⭐ 166 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护

**为 AI agent 提供本地 Markdown 记忆系统，笔记兼容 Obsidian 与 Git**

基于 MCP 的本地 agent 记忆系统：通过 hooks 记录对话位置与哈希，后台 fork 会话每九条回答审查并提炼对话，生成带来源引用的 Markdown 笔记，按 Scope/Domain/Person 三个知识空间组织，用 derived-from 链接决策依据并在来源变更时标记复核。检索默认用本地 BM25 索引，可选 Ollama 与 bge-m3 做语义搜索。支持 Claude Code、Codex CLI、Antigravity、Kiro 等环境，需要 Python 3.11+ 与 Git，作者声明当前为公开测试版。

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

- 对话经后台 fork 会话审查后提炼为带来源的 Markdown 笔记
- 三知识空间（Scope/Domain/Person）与 derived-from 决策溯源链接
- 来源笔记变更时自动标记依赖它的决策待复核
- 治理规则（宪法/章程）独立存放，每次发布记录文件哈希

## 适用场景

- 让 agent 跨会话记住项目决策及其依据
- 用 Obsidian 浏览和编辑 agent 产生的知识图谱
- 在多个 agent 应用间共享同一份本地记忆库

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A local Markdown memory for your agents. Conversations become linked notes with sources, ready for the next time yo
> L154: OSK requires Python 3.11 or later and Git. Search uses a local BM25 index by default. You can add semantic search 

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 7 点)"
    x-axis ["2026-11-16", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-23"]
    y-axis "stars" 66 --> 175
    line [76, 75, 76, 163, 165, 166, 166]
```

2026-11-16 76 → 2026-12-23 166（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `410a83114c0e` · [字段定义](../../DATASET.md)*
