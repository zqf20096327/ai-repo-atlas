# Marker-Inc-Korea/AutoRAG

⭐ 7,006 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · 组织维护

**个人图书管理员 agent：检索、阅读并引用本地文件回答问题**

AutoRAG 2.0 将原 RAG AutoML 工具重构为个人图书管理员 agent：对本机文件、消息应用（Slack/KakaoTalk/Telegram 等）、GitHub、Obsidian 及编码 agent 会话做混合关键词+语义检索，带 reranker，回答附带出处引用。提供桌面应用 Dazzi、TUI、CLI、Telegram/Discord messenger、MCP server、TypeScript API 等多种使用面。语义索引用本地 Qwen3-Embedding-0.6B 引擎，密钥存于系统加密存储。原 RAG AutoML 工具移入 legacy/ 目录，处于维护模式，仍通过 PyPI 发布。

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
- 本地嵌入式索引（Qwen3-Embedding-0.6B，1024 维），内容默认不上传远端
- 多使用面：桌面应用、TUI、CLI、Telegram/Discord、MCP server、TypeScript API
- 重复文件检测与版本堆叠（Latest/Similar/Exact 标签）

## 适用场景

- 在本地文件和聊天记录中提问并获得带引用的回答
- 让编码 agent 通过 MCP server 检索我的文件
- 自动整理和去重文件夹中的新文件
- 在 Finder/Explorer 右键菜单直接询问文件内容

## 场景标签

`语义搜索` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: **Your personal librarian agent: it finds, reads, and cites anything on your computer.**
> L35: > This repository now hosts **AutoRAG 2.0**, a complete reimagining of AutoRAG as a personal librarian agent for yo
> L139: |**MCP server**|Feeding retrieval to Claude Code, Codex, and other agents|AutoRAG Lite MCP Server|

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 5573 --> 7136
    line [5703, 5732, 5818, 5846, 5897, 6003, 6014, 6082, 6094, 6142, 6157, 6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488, 6535, 6664, 6816, 7006, 7006]
```

2026-11-12 5,703 → 2026-12-11 7,006（+1,303）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `4d0471550e2a` · [字段定义](../../DATASET.md)*
