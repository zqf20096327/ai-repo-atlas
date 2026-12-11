# codexu/note-gen

⭐ 13,116 · TypeScript · GPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/codexu/note-gen) · [官网](https://notegen.top) · 个人维护 · 中文 README

**本地优先的 Markdown 笔记应用：随手记录，AI 整理成结构化笔记**

NoteGen 将记录与整理分离：用户先以文字、语音、截图、链接、文件等形式随手保存素材，之后按标签/时间/类型筛选素材，通过模板或描述让模型将其整理为摘要、报告、文章等 Markdown 结构，再在编辑器中继续加工。笔记以普通 Markdown 文件存放在用户工作区，可配合 Git 与其他编辑器。支持接入自配置的模型服务商，提供 RAG 知识库（向量+关键词+模糊检索、可选重排）、LLM Wiki、Agent 模式、MCP 与可安装 Skills。桌面端 Windows/macOS/Linux 提供安装包（Beta），Android/iOS 为 Alpha；同步支持官方服务、自托管及 GitHub/S3/WebDAV 等第三方。当前多平台标注为 Beta/Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记录与整理分离：素材先保存，事后选中整理为 Markdown 笔记
- RAG 知识库：向量检索配合关键词/模糊检索与可选重排器
- LLM Wiki 随源材料变化自动更新，带原文引证
- 同步可选官方服务、自托管、GitHub/S3/WebDAV 等多种方式

## 适用场景

- 把会议录音、截图事后整理成会议纪要
- 平时攒链接和阅读片段，周末整理成研究笔记
- 按标签筛选近期记录生成周报
- 针对本地笔记和资料以问答方式检索内容

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: A local-first Markdown app that helps you collect scattered information and organize it into clear notes with AI.
> L101: NoteGen connects to the AI providers and models you configure. You can use different models for chat, writing, emb

## 星数曲线

```mermaid
xychart-beta
    title "codexu/note-gen 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 13002 --> 13126
    line [13012, 13016, 13018, 13020, 13024, 13027, 13031, 13034, 13037, 13040, 13044, 13050, 13058, 13064, 13072, 13081, 13087, 13095, 13096, 13101, 13116, 13116]
```

2026-11-12 13,012 → 2026-12-11 13,116（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `b55e1f47a98e` · [字段定义](../../DATASET.md)*
