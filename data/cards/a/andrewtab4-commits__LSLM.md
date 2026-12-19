# andrewtab4-commits/LSLM

⭐ 25 · HTML · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/andrewtab4-commits/LSLM) · [官网](https://huggingface.co/NoMusic/LSLM-1) · 个人维护

**本地运行的小型语言模型应用：从可换知识包检索事实并引用出处作答**

LSLM 是一个本地运行的问答应用：小模型只负责理解问题、推理和生成回答，事实存放在磁盘上的可增删、替换、组合的知识包中；提问时通过工具调用检索知识包（SQLite FTS5/BM25 全文搜索），仅根据检索到的段落作答并为每个事实给出引用，无出处时明说。当前版本基于 IBM Granite 4.2 3B 加 LoRA 适配器（150 题正确率 72%→92%），通过 llama.cpp 在 macOS/Windows/Linux 离线运行，整包约占 3 GB 内存；自带 Simple English Wikipedia 包构建脚本，训练工具与运行时分离。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 知识包外置：磁盘上可添加/替换/组合，无需重训模型即可更新知识
- 每个事实引用来源，检索不到时明说而非猜测
- SQLite FTS5/BM25 全文检索，按需读盘，大包几乎不占内存
- 可从 Wikipedia dump 构建知识包，另含 LoRA 微调与评测脚本

## 适用场景

- 离线在本地笔记本上对 Wikipedia 类知识库做带引用的问答
- 用自己的笔记或文档构建可替换的知识包并据此回答
- 开发/评测基于知识包检索的小模型微调方案

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **LSLM is a logical small language model: it reasons and talks, but looks facts up in swappable
> L15: When a question needs a fact, LSLM searches the enabled packs, reads what it found and answers
> L64: question ──► model ──► search_knowledge("keywords") ──► packs (SQLite full-text, on disk)

## 星数曲线

```mermaid
xychart-beta
    title "andrewtab4-commits/LSLM 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-19"]
    y-axis "stars" 3 --> 27
    line [5, 7, 23, 25, 25]
```

2026-12-05 5 → 2026-12-19 25（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b20307cb87be` · [字段定义](../../DATASET.md)*
