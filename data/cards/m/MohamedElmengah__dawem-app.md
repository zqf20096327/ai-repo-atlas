# MohamedElmengah/dawem-app

⭐ 3 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/MohamedElmengah/dawem-app) · [官网](https://dawem-app.vercel.app) · 个人维护

**面向学习者的 AI 学习计划与 RAG 问答平台**

Dawem 是一个学习规划平台：上传 PDF/TXT/MD 或粘贴笔记，生成带页码/来源引用的学习计划；或无文件时由 AI 从目标生成渐进式课程。每日路线图将学习主题与互动测验配对，按顺序解锁，含 XP、连续打卡、社交挑战与排行榜。后端 FastAPI + RAG（sentence-transformers/ChromaDB 本地或 Gemini Embeddings 云端），Flutter 客户端支持 Android APK 与 Web PWA，LLM 提供多提供商自动故障转移（Gemini→Groq→OpenRouter）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于上传资料的 RAG 学习计划生成，带页码/来源引用
- 每日主题+测验配对、顺序解锁与打卡连续性机制
- Gemini/Groq/OpenRouter 多提供商自动故障转移
- Flutter 实现 Android APK 与 Web PWA 双端交付，支持英/阿双语

## 适用场景

- 把一本大书或课程讲义拆解为每日学习计划
- 为计划中的每个主题自动生成互动测验
- 通过打卡、XP 和排行榜维持学习连续性

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L4:  AI-powered study roadmap &amp; habit consistency platform
> L22:  - Upload a `.pdf`, `.txt`, or `.md` file (or paste notes) to generate a study plan grounded strictly in your mater
> L49: |**Embeddings & RAG**|`sentence-transformers` + ChromaDB (local) / Gemini Embeddings + SQLite (cloud)|Per-user isol

## 星数曲线

```mermaid
xychart-beta
    title "MohamedElmengah/dawem-app 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c805b6354024` · [字段定义](../../DATASET.md)*
