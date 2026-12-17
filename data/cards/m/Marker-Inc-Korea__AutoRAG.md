# Marker-Inc-Korea/AutoRAG

⭐ 6,335 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · [官网](dazziapp.com) · 组织维护 · 中文 README

**本地优先的个人图书管理员 agent：检索、读取并引用你电脑上的文件**

AutoRAG 2.0 是本地优先的 agentic RAG 工具：对本地文件做增量 CDC 分块、SPLADE 稀疏检索与本地 EmbeddingGemma 2 向量检索的混合搜索，回答经两阶段验证并附证据引用。以 npm/bun 安装的 @autorag/librarian 为核心，提供 CLI、终端 UI、MCP server 与 TypeScript SDK 四种使用面；配套官方桌面应用 Dazzi 增加消息应用/GitHub/Obsidian 等数据源搜索、重复文件检测与 Quick Look 预览。最低 8 GB 内存。原 RAG AutoML 工具移入 legacy/ 目录，仅维护模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：CDC 分块 + SPLADE 稀疏 + 本地 EmbeddingGemma 2 向量 + reranker
- 两阶段验证回答与 EvidenceLedger 证据账本
- MCP server 可被 Claude Code/Codex/Cursor 等编码 agent 调用
- 检索日志支持导出 LightGBM/XGBoost 学习排序模型

## 适用场景

- 在本地文件、聊天记录和代码会话中搜索并获取带引用的回答
- 让编码 agent 通过 MCP 无模型检索我的文件
- 让 agent 自动整理和分拣新下载到文件夹的文件
- 检测并合并 final/final-v3 类重复文档版本

## 场景标签

`RAG` `语义搜索` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: **Your personal librarian agent: an open-source (Apache-2.0) local-first agentic RAG harness that finds, reads, veri
> L98: - **Hybrid local retrieval + instant file-name search:** Incremental CDC chunking, SPLADE sparse search, and local 
> L176: |**MCP server**|Feeding retrieval to Claude Code, Codex, Cursor, and Hermes|AutoRAG Lite MCP Server|

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 5902 --> 7121
    line [6003, 6014, 6082, 6094, 6142, 6157, 6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488, 6535, 6664, 6816, 7006, 7010, 6680, 6796, 6963, 7016, 7020]
```

2026-11-18 6,003 → 2026-12-17 7,020（+1,017）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `dd9f0339c924` · [字段定义](../../DATASET.md)*
