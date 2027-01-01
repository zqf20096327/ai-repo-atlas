# codedogQBY/ReadAny

⭐ 3,125 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/codedogQBY/ReadAny) · [官网](https://codedogqby.github.io/ReadAny/) · 个人维护 · 中文 README

**本地优先的 AI 电子书阅读器：语义搜索、RAG 问答与知识管理**

面向读者的跨平台电子书应用（Tauri 桌面端 + Expo 移动端），支持 10+ 格式导入，核心机制为向量化检索 + BM25 混合语义搜索、基于阅读上下文的 RAG 对话、本地嵌入与本地向量存储实现离线可用；另有 5 色高亮、Markdown 笔记、5 种格式导出、TTS 朗读、阅读统计与 WebDAV 跨设备同步。用户需自行在设置中填入 AI 服务的 API Key 才启用对话功能，移动端开发构建不支持 Expo Go。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量化 + BM25 混合语义搜索
- 基于当前书籍/选段上下文的 RAG 对话，回答附来源定位
- 本地嵌入与本地向量存储，支持离线
- 支持 OpenAI、Claude、Gemini、Ollama、DeepSeek 等多种接入方式

## 适用场景

- 向自己的藏书提问，让 AI 依据原文回答
- 按语义查找书中概念而非仅关键词匹配
- 用高亮和笔记建立私有阅读知识库并跨设备同步
- 用 TTS 听书并统计阅读习惯

## 场景标签

`RAG` `语义搜索` `知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9:  ReadAny helps you ask questions about books, find ideas by meaning, and build a private reading knowledge base with
> L29: - **Chat with your library** - Ask questions about the current book or selected passages, with answers grounded in 
> L31: - **Keep knowledge private** - Local embeddings and a local vector store keep your books, highlights, and notes off

## 星数曲线

```mermaid
xychart-beta
    title "codedogQBY/ReadAny 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3033 --> 3133
    line [3041, 3046, 3048, 3051, 3053, 3058, 3067, 3074, 3079, 3080, 3083, 3089, 3090, 3093, 3098, 3100, 3102, 3104, 3106, 3110, 3115, 3119, 3117, 3116, 3121, 3125, 3125]
```

2026-12-03 3,041 → 2027-01-01 3,125（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b95a00b4801a` · [字段定义](../../DATASET.md)*
