# valpere/session-indexer

⭐ 42 · Go · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/valpere/session-indexer) · [官网](https://valpere.github.io/projects/session-indexer/) · 个人维护

**对个人 Claude Code 会话历史做逐项目语义检索的 CLI 工具**

面向单个开发者本机使用：把 Claude Code 的 JSONL 会话转录挖掘入库到项目内 `.claude/sessions.db`（SQLite），检索时用 Ollama 的 bge-m3 嵌入做语义搜索，Ollama 不可用时回退到 FTS5 BM25。提供 `mine`/`search`/`embed` 等子命令、Stop hook 在会话结束自动入库（有 50s 截止时间与幂等重建）、可选的 `distill` 事实层（LLM 调用，带 `--context-cap`/`--batch` 成本控制参数）、`make eval` 在 LoCoMo 基准上输出 Recall@k/MRR。明确限定单机单用户，不做团队共享记忆。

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

- JSONL 转录入 SQLite，bge-m3 语义检索 + FTS5 BM25 自动回退
- Stop hook 会话结束自动入库，mine 幂等可从转录重建数据库
- distill 事实层带 --context-cap/--batch 调用成本控制参数
- make eval 在 LoCoMo 基准输出 Recall@k/MRR/延迟

## 适用场景

- 隔周回到项目时按语义查找『我们之前怎么决定 X』
- 跨数十次历史会话检索讨论内容而非逐个 grep
- 为过往沉淀的事实回溯到原始会话文本片段

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L6: Per-project semantic search over Claude Code session history. Indexes JSONL
> L8: (Ollama) with FTS5 BM25 fallback. Recall is on demand (`/recall`, `search`) —
> L196: When Ollama is unavailable or the store has zero embeddings, `search` falls back

## 星数曲线

```mermaid
xychart-beta
    title "valpere/session-indexer 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-13 42 → 2026-12-12 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `ce6258a286dc` · [字段定义](../../DATASET.md)*
