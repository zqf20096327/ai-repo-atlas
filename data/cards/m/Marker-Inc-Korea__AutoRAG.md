# Marker-Inc-Korea/AutoRAG

⭐ 6,335 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · [官网](dazziapp.com) · 组织维护 · 中文 README

**本地优先的个人文件检索 agent：跨 PDF/邮件/聊天语义搜索并给出带引用回答**

本仓库提供 AutoRAG 2.0：本地运行的 agentic RAG 引擎，含 CLI、MCP 服务器与 TypeScript SDK（@autorag/librarian），在本地对 PDF、Office、邮件、消息应用、编码会话等文件做混合关键词+语义检索与重排，并生成带证据引用的两阶段回答；索引与嵌入（EmbeddingGemma 2）在本机运行，默认只读沙箱。桌面应用 Dazzi 为官方发行版。原 Python 版 RAG AutoML 工具移入 legacy/ 目录，仅维护模式。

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

- 本地混合检索：CDC 分块 + SPLADE 稀疏检索 + 本地 EmbeddingGemma 2 向量
- 两阶段验证回答与 EvidenceLedger 证据账本
- MCP 服务器可接入 Claude Code、Codex、Cursor 等编码 agent
- 检索日志（ranking.db）可导出训练 LightGBM/XGBoost 排序器

## 适用场景

- 在本地文档、邮件和聊天记录中做带引用的语义问答
- 给编码 agent 提供无模型的本地文件搜索 MCP 服务器
- 把检索日志导出训练 Learning-to-Rank 排序模型

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **Your personal librarian agent: an open-source (Apache-2.0), local-first, no-Docker agentic RAG harness, CLI, and M
> L120: Everything behind Dazzi's search and curation is **Apache-2.0** in `@autorag/librarian` — runnable standalone on *
> L123: - **Two-phase verified answers & evidence ledger:** Streams a fast first answer, then verifies claims in place (`r

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 5914 --> 7120
    line [6014, 6082, 6094, 6142, 6157, 6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488, 6535, 6664, 6816, 7006, 7010, 6680, 6796, 6963, 7016, 7020, 6335]
```

2026-11-19 6,014 → 2026-12-18 6,335（+321）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `6b2cebc5e034` · [字段定义](../../DATASET.md)*
