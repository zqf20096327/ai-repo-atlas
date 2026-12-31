# lpaiu-cs/osk-system

⭐ 169 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/lpaiu-cs/osk-system) · 个人维护 · 中文 README

**为 AI agent 提供本地 Markdown 文件形式的溯源记忆系统**

以 MCP 工具形式为 AI agent 提供基于本地 Markdown 文件的记忆系统：通过 hooks 捕获对话，由后台会话（每九条回答触发一次）提炼为带来源链接的笔记，组织为 Scope/Domain/Person 三个知识空间，并用 derived-from 链接在源内容变化时标记待复核的决策。笔记兼容 Obsidian 与 Git。运行要求 Python 3.11+ 与 Git，检索默认使用本地 BM25 索引。提供 v7.2.1 安装 ZIP，并附宪法/细则/引擎规范等治理文档。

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

- 对话经捕获—提炼—连接—召回—复核流程转为带来源的 Markdown 笔记
- 每九条回答触发后台 fork 会话评审，部分环境支持父级 KV-cache 继承
- 兼容 Obsidian 图谱与 Git，支持文件夹保护与变更审批/回滚
- 默认 BM25 本地检索，可选 Ollama + bge-m3 语义检索

## 适用场景

- 让 Claude Code/Codex CLI 等 agent 跨会话保留项目决策及其依据
- 用 Obsidian 查看 agent 积累的知识图谱
- 多设备间通过私有 Git 远程同步 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L6:  A local Markdown memory for your agents. Conversations become linked notes with sources, ready for the next time yo
> L156: OSK requires Python 3.11 or later and Git. Search uses a local BM25 index by default. You can add semantic search 
> L143: OSK counts each conversation separately. Short chats do not add up to nine answers. A review may find nothing wort

## 星数曲线

```mermaid
xychart-beta
    title "lpaiu-cs/osk-system 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-21", "2026-12-26", "2026-12-31"]
    y-axis "stars" 66 --> 178
    line [76, 75, 76, 163, 165, 166, 165, 169]
```

2026-11-23 76 → 2026-12-31 169（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `92b82d5ec9fa` · [字段定义](../../DATASET.md)*
