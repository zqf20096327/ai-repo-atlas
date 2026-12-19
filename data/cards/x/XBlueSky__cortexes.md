# XBlueSky/cortexes

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/XBlueSky/cortexes) · [官网](https://cortexes.pages.dev) · 个人维护 · 中文 README

**为 Claude Code 提供会话记录、知识蒸馏与混合检索的个人知识库插件**

以 Claude Code 插件形式安装，将每次编码会话自动记录为 vault 中的 markdown 条目，经蒸馏生成 Notes/Projects 页面，检索时用 OpenAI embeddings+ChromaDB 语义搜索与本地 BM25 兜底。vault 以纯 markdown+git 为唯一事实来源，向量索引为可重建的派生数据；hooks 在会话开始注入相关记忆、结束时过滤转写并提交。无 OpenAI key 时 BM25 全程本地运行；自述无服务器、无账号、无遥测。面向使用 Claude Code 的开发者做个人知识沉淀与跨会话记忆。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话结束自动生成报告（commits、发现、决策）并写入 vault
- 语义搜索（OpenAI embeddings + ChromaDB）支持中英文混合查询，BM25 本地兜底
- 从原始会话记录蒸馏经验、约定与关键决策
- 会话开始检测当前仓库并注入相关记忆

## 适用场景

- 让 Claude Code 记住跨会话的项目决策与经验教训
- 把日常编码会话沉淀成可搜索的个人知识库
- Obsidian vault 中管理蒸馏后的技术笔记

## 场景标签

`Agent 记忆` `知识库管理` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A personal knowledge vault plugin for Claude Code — session recording, memory distillation, semantic retrieval.
> L24: - **Semantic search** — OpenAI embeddings + ChromaDB, with mixed Chinese/English
> L100: `OPENAI_API_KEY` is **optional**. Setting it enables embeddings, and with

## 星数曲线

```mermaid
xychart-beta
    title "XBlueSky/cortexes 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-19"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-20 25 → 2026-12-19 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `f72e2104006a` · [字段定义](../../DATASET.md)*
