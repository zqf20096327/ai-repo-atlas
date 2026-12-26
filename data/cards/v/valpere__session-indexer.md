# valpere/session-indexer

⭐ 42 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/valpere/session-indexer) · [官网](https://valpere.github.io/projects/session-indexer/) · 个人维护

**开发者的 Claude Code 会话历史本地语义搜索工具**

面向单个开发者在单机上使用的 CLI 工具：读取项目内 Claude Code 的 JSONL 会话转录，分块写入项目 .claude/ 目录下的 SQLite 库；检索时通过 Ollama 的 bge-m3 嵌入做语义相似度匹配，Ollama 不可用时回退到 SQLite FTS5 BM25。提供 mine/search/embed/distill/sessions 等子命令，Stop hook 在会话结束时自动索引，另有通过 LLM 蒸馏主谓宾事实、可回溯 source_chunk_id 的 facts 层。构建依赖 Go 1.26.12+，嵌入依赖本地或 Ollama Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- JSONL 转录 → 每项目独立 SQLite 库，mine 幂等可重建
- bge-m3 嵌入检索，FTS5 BM25 作为回退路径
- LLM 蒸馏 facts 层，带置信度阈值与 supersession 机制
- --context-cap/--batch 控制 Ollama Cloud 调用量

## 适用场景

- 隔周回到项目时按语义找'之前关于 X 决定了什么'
- 用 /recall 或 search 命令检索跨会话的讨论内容
- 从蒸馏事实回溯到原始会话文本核实出处

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L6: Per-project semantic search over Claude Code session history. Indexes JSONL
> L46: - **Ollama** — for vector embeddings (optional but recommended)
> L196: When Ollama is unavailable or the store has zero embeddings, `search` falls back

## 星数曲线

```mermaid
xychart-beta
    title "valpere/session-indexer 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-27 42 → 2026-12-26 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `c4b1a4479b75` · [字段定义](../../DATASET.md)*
