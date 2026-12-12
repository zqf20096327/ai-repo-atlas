# Marker-Inc-Korea/AutoRAG

⭐ 6,680 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · 组织维护

**本地优先的私人图书馆员 Agent：检索、问答并引用本机文件**

开源（Apache-2.0）的本地 agentic RAG 引擎，配套 Dazzi 桌面应用。对本地文件与已登录的消息源（Slack、Telegram、KakaoTalk、GitHub、Obsidian 等）做混合检索（关键词+语义+重排序），回答的每个声明附带出处片段，并提供两阶段答案校验、重复文件归并、Quick Look 预览与文件夹自动化。引擎以 npm 包形式独立运行于 CLI/TUI/MCP server/TypeScript API 多种入口，最低 8 GB 内存。原 RAG AutoML 版本移入 legacy/ 目录，维护模式下继续发布。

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

- 混合检索（SPLADE 稀疏 + 本地 EmbeddingGemma 2 向量 + 重排序），索引在本地机器上运行
- 两阶段验证回答与 EvidenceLedger 证据台账，声明与出处片段关联
- 提供 MCP server 与 Lite 模式，可被 Claude Code、Codex、Cursor 等调用
- 多入口：桌面应用、TUI、CLI、Messenger（Telegram/Discord）、TypeScript SDK

## 适用场景

- 用自然语言提问并让回答引用本机文件中的原文
- 把消息软件、网盘、GitHub 等来源与本地文件放在同一个搜索里
- 让编码类 Agent 通过 MCP 无模型地检索本机文件
- 对新增文件设置触发器自动分类整理

## 场景标签

`RAG` `文档问答` `语义搜索` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L5: **Your personal librarian agent: an open-source (Apache-2.0) local-first agentic RAG harness that finds, reads, veri
> L99: - **Two-phase verified answers & evidence ledger:** Streams a fast first answer, then verifies claims in place (`re
> L152: |**MCP server**|Feeding retrieval to Claude Code, Codex, Cursor, and Hermes|AutoRAG Lite MCP Server|

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 5605 --> 7137
    line [5732, 5818, 5846, 5897, 6003, 6014, 6082, 6094, 6142, 6157, 6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488, 6535, 6664, 6816, 7006, 7010]
```

2026-11-13 5,732 → 2026-12-12 7,010（+1,278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `18a561e302a5` · [字段定义](../../DATASET.md)*
