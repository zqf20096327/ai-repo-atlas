# Marker-Inc-Korea/AutoRAG

⭐ 6,441 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · 组织维护

**本地优先的个人图书馆 Agent：检索并引用电脑里的文件**

AutoRAG Agent 是面向办公室工作的本地文件检索 Agent（2.0 版），原 RAG AutoML 工具移入 legacy/ 目录并保持维护模式。核心机制：混合关键词+语义检索配 reranker，回答附带引用出处；语义索引用 MinSync 本地 Qwen3-Embedding-0.6B 引擎在机器上运行。可同时检索 Slack/KakaoTalk/Telegram 等消息源与 GitHub、Obsidian、编码 Agent 会话。通过桌面应用 Dazzi、TUI、CLI、Messenger、MCP server、TypeScript API 等多种界面提供。最低需 8 GB 内存。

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

- 混合关键词+语义检索并配 reranker，回答链接原文出处
- 本地嵌入引擎（Qwen3-Embedding-0.6B），文件内容默认不发送远端
- 多数据源检索：消息应用、GitHub、Obsidian、编码 Agent 会话等
- 提供桌面应用/TUI/CLI/MCP server/TypeScript API 多种使用界面

## 适用场景

- 用自然语言询问并让 AI 引用本地文件回答
- 把本地文件检索接入 Claude Code 等编码 Agent（MCP）
- 从 Telegram/Discord 聊天应用中查询电脑资料

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L5: **Your personal librarian agent: it finds, reads, and cites anything on your computer.**
> L23: - **Fast file search.** Hybrid keyword + meaning search with a reranker finds files by what is inside them, and eve
> L86: - **Embedded on your machine.** Semantic indexing runs on MinSync's local

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5052 --> 6567
    line [5246, 5251, 5178, 5408, 5634, 5671, 5703, 5732, 5818, 5846, 5897, 6003, 6014, 6082, 6094, 6142, 6157, 6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441]
```

2026-11-01 5,246 → 2026-12-04 6,441（+1,195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `42be26617585` · [字段定义](../../DATASET.md)*
