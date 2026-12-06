# RecursiveIntell/Gloss

⭐ 47 · Rust · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/RecursiveIntell/Gloss) · 组织维护

**本地优先的桌面研究笔记本：来源导入、溯源对话与引用**

基于 Tauri 2 与 Rust 的本地优先桌面笔记本，面向希望从来源导入到模型回答路径可审查的用户。功能覆盖笔记本隔离目录、多格式来源导入（PDF/DOCX/EPUB/URL/YouTube 字幕等）、SQLite FTS5/BM25 与本地 HNSW 稠密检索融合、带引用与回执的对话，以及报告/摘要/闪卡等结构化 Studio 输出。限制：仅以源码分发，无签名安装包与升级流程；交互式模型对话需配置 provider，实时模型覆盖窄且依赖环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- SQLite FTS5/BM25 + 本地 HNSW 稠密检索与倒数排名融合
- 来源级 provider 适配器：Ollama、llama.cpp、OpenAI、Anthropic
- .glosspkg.tar.gz 可移植笔记本归档，逐文件 SHA-256 校验
- 报告/摘要/闪卡/时间线等结构化输出，LLM 不可用时提供确定性回退

## 适用场景

- 在本地导入文献与资料，进行带引用的溯源对话
- 从导入来源生成学习材料：大纲、FAQ、闪卡、测验、学习指南
- 管理可导出备份且数据完全留在本地的笔记本

## 场景标签

`知识库管理` `RAG` `文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: > A local-first desktop notebook for source-grounded research and chat.
> L130: - Source-level provider adapters exist for Ollama, llama.cpp, OpenAI, and Anthropic. Automated transport contracts
> L133: - SQLite FTS5/BM25 and local HNSW dense retrieval with reciprocal-rank fusion.

## 星数曲线

```mermaid
xychart-beta
    title "RecursiveIntell/Gloss 星数(近 3 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-06"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-11-06 46 → 2026-12-06 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `58446954266e` · [字段定义](../../DATASET.md)*
