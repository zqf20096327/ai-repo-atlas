# lpaiu-cs/osk-system

⭐ 165 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护 · 中文 README

**为 AI 代理提供本地 Markdown 记忆库，笔记带来源、兼容 Obsidian**

osk-system 是一个面向 AI 代理的本地记忆系统：代理完成对话后，按『宪法/细则』等治理文档中的规则将对话提炼为带来源链接的 Markdown 笔记，存入本地 vault，兼容 Obsidian 与 Git 同步。工作流分为捕获、审阅提炼、关联组织、回忆、重审五步，支持三种知识空间（Scope/Domain/Person）与文件夹保护回滚。通过 hooks 自动捕获对话，依赖 Claude Code、Codex CLI 等宿主应用的支持程度不同（A/B/C 分级）。要求 Python 3.11+ 与 Git，搜索默认用本地 BM25，可选 Ollama + bge-m3 做语义搜索。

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

- 对话自动提炼为带来源与 derived-from 链接的 Markdown 笔记，兼容 Obsidian 图谱
- 宪法/细则/引擎规格等治理文档约束笔记的写入、拆分与重审规则
- 后台 fork 会话审阅（Claude Code/Codex CLI A 级）与按应用分级的能力矩阵
- 文件夹保护：保留最后批准版本，可整体审核或回滚更改

## 适用场景

- 让多个代理（Claude Code/Codex 等）共享同一份本地项目知识库
- 把运维经验（如故障原因与恢复步骤）沉淀为可检索的带源笔记
- 源笔记变更时自动标记受影响的旧决策以供复查
- 跨设备通过私有 Git 远程同步代理记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A local Markdown memory for your agents. Conversations become linked notes with sources, ready for the next time yo
> L48: So I started `osk-system` with a constitution. It sets out **what to keep and what to discard, when to split topics
> L156: OSK requires Python 3.11 or later and Git. Search uses a local BM25 index by default. You can add semantic search 

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-26", "2026-12-27"]
    y-axis "stars" 66 --> 175
    line [76, 75, 76, 163, 165, 166, 165, 165]
```

2026-11-20 76 → 2026-12-27 165（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d092e641eaa4` · [字段定义](../../DATASET.md)*
