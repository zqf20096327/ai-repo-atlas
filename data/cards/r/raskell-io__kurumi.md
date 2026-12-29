# raskell-io/kurumi

⭐ 11 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/raskell-io/kurumi) · [官网](https://kurumi.raskell.io/) · 组织维护

**本地优先 AI 笔记应用：Markdown 笔记+语音转录+AI 召回**

以 PWA 与桌面应用形式提供的个人记忆助手：捕获 Markdown 笔记（双链、标签、嵌入、画布、PDF 标注）、语音备忘与会议（转录并抽取待办/决定/跟进），支持语义搜索、带引用的笔记问答、知识图谱与数据库视图。基于 Automerge CRDT 同步，可经 Cloudflare 同步服务器或 Git/S3/WebDAV/Azure 等自选存储同步。Whisper 转录与语义搜索在浏览器本地离线运行；可选 OpenAI/Anthropic/Groq 等 API key 启用更强的摘要、可操作笔记的 Agent 与语音对话。MIT 许可，可源码运行，另提供未签名的 Mac/Windows/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Whisper 转录、语义搜索与小型文本模型在浏览器本地离线运行
- Automerge CRDT 同步，支持 Cloudflare 同步服务器、Git/S3/WebDAV/Azure/本地文件夹
- [[links]] 双链、知识图谱、数据库视图与 live queries
- 可导入 Notion/Obsidian/Roam/Evernote，随时导出 Markdown/JSON

## 适用场景

- 离线本地记录笔记与语音备忘，AI 召回带引用回答问题
- 会议转录后自动整理待办、决定与跟进事项
- 用自有存储在多设备间同步笔记并端到端加密
- 从 Notion/Obsidian/Roam/Evernote 迁移 Markdown 笔记

## 场景标签

`知识库管理` `知识图谱` `语义搜索` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L28: Kurumi (クルミ, "walnut" in Japanese — because it looks like a brain) is a personal memory assistant built as a local-
> L48: **AI, on your terms.** Whisper transcription, semantic search and small text models run in the browser and work off
> L5:  A local-first, AI-native second brain.

## 星数曲线

```mermaid
xychart-beta
    title "raskell-io/kurumi 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-26 11 → 2026-12-29 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f67fda83474f` · [字段定义](../../DATASET.md)*
