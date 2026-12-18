# lpaiu-cs/osk-system

⭐ 165 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护 · 中文 README

**给 AI agent 提供本地 Markdown 长期记忆的 MCP 系统**

osk-system 将 agent 对话沉淀为带来源链接的本地 Markdown 笔记库，兼容 Obsidian 与 Git。通过 hooks 自动捕获对话，后台 fork 会话按规则（宪法/章程）审阅并蒸馏笔记，组织为 Scope/Domain/Person 三个知识空间；检索默认用本地 BM25 索引。支持 Claude Code、Codex CLI、Antigravity、Kiro 等环境，需 Python 3.11+ 与 Git，作者声明当前为 public beta，日常在 Windows 11 使用。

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

- 对话经 hooks 捕获后由 fork 会话按九轮答案周期审阅蒸馏
- 笔记带来源与 derived-from 链接，源变更时标记关联决策复审
- 三个知识空间（Scope/Domain/Person）与 _governance 治理文档
- 本地 BM25 检索，可选 Ollama + bge-m3 语义检索

## 适用场景

- 让 Claude Code/Codex 等 agent 跨会话记住项目决策与原因
- 在 Obsidian 中浏览和编辑 agent 积累的知识图谱
- 多个 agent 通过同一 vault 共享项目记忆

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A local Markdown memory for your agents. Conversations become linked notes with sources, ready for the next time yo
> L9:  Model Context Protocol
> L84: 1. **Capture** — Hooks record the location and hash of each exchange. The full transcript stays in the original app

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-18"]
    y-axis "stars" 66 --> 174
    line [76, 75, 76, 163, 165, 165]
```

2026-11-11 76 → 2026-12-18 165（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `1f56d5ea5fb5` · [字段定义](../../DATASET.md)*
