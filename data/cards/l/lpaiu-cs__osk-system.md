# lpaiu-cs/osk-system

⭐ 169 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护 · 中文 README

**为 AI agent 提供本地 Markdown 记忆库，支持溯源与决策重审**

基于 MCP 的 agent 记忆系统：通过 hooks 捕获对话位置与哈希，由后台 fork 会话每九条回答复核一次对话，蒸馏出带来源的 Markdown 笔记，存入本地 vault（兼容 Obsidian 与 Git）。笔记用 derived-from 链接决策与依据，来源变更时自动标记需重审的决策。知识组织为 Scope/Domain/Person 三个空间，治理规则（宪法/细则/引擎规范）独立存放于 _governance/。要求 Python 3.11+ 与 Git；默认 BM25 检索，可加 Ollama + bge-m3 语义检索。作者自述处于 public beta，日常仅在 Windows 11 使用。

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

- hooks 捕获 + 后台 fork 会话定期复核对话并蒸馏笔记
- 笔记与来源以 derived-from 链接，来源变更触发决策重审标记
- 本地 Markdown vault，兼容 Obsidian 图谱与 Git 历史
- 按 agent 环境给出 A/B/C 分级的复核支持矩阵

## 适用场景

- 让 Claude Code/Codex 等 agent 跨会话保留项目决策及其原因
- 在 Obsidian 中浏览和维护 agent 积累的项目知识图谱
- 上游资料变动后回顾哪些旧决策需要重新评估

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L3:  osk-system — Let your sessions grow into knowledge.
> L9:  Model Context Protocol
> L80: 1. **Capture** — Hooks record the location and hash of each exchange. The full transcript stays in the original app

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ab147a300abb` · [字段定义](../../DATASET.md)*
