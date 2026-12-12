# Marker-Inc-Korea/AutoRAG

⭐ 7,010 · TypeScript · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · 组织维护

**个人图书馆 Agent：检索、阅读并引用你电脑上的文件**

本仓库为 AutoRAG 2.0，定位为个人图书馆 agent，可在终端 UI、CLI、Telegram/Discord、MCP server、TypeScript API 等多种入口运行，桌面应用 Dazzi 为其配套 app。核心机制包括混合关键词+语义检索与 reranker、带引用链接的回答、重复文件检测、文件夹自动化，以及通过 MinSync 的本地 EmbeddingGemma 引擎在本机做语义索引；支持接入 Slack、KakaoTalk、邮件、GitHub、Obsidian 等数据源。原 RAG AutoML 工具移入 legacy/ 目录，处于维护模式，仍通过 PyPI 发布。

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

- 混合关键词+语义检索带 reranker，回答附出处引用
- 本地 EmbeddingGemma 引擎在本机运行语义索引
- 重复文件检测与版本堆叠（Latest/Similar/Exact）
- 提供 CLI、TUI、Telegram/Discord、MCP server、TypeScript API 多入口

## 适用场景

- 用自然语言提问并让 agent 读取本地文件给出带引用的回答
- 让 coding agent 通过 MCP server 检索本地文件
- 整理与去重大量文档副本并追踪版本历史
- 从 Telegram/Discord 等聊天应用查询文件

## 场景标签

`知识库管理` `RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: **Your personal librarian agent: it finds, reads, and cites anything on your computer.**
> L35: > This repository now hosts **AutoRAG 2.0**, a complete reimagining of AutoRAG as a personal librarian agent for yo
> L139: |**MCP server**|Feeding retrieval to Claude Code, Codex, and other agents|AutoRAG Lite MCP Server|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `4c933f0f6658` · [字段定义](../../DATASET.md)*
