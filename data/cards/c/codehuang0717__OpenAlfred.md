# codehuang0717/OpenAlfred

⭐ 26 · Python · 推送 2026-11-18 · [GitHub](https://github.com/codehuang0717/OpenAlfred) · 个人维护 · 中文 README

**面向学生与自学者的自托管 AI 学习助手：笔记问答、主动提醒与长期记忆**

OpenAlfred 是一个自托管的个人 AI 学习助理，后端为 Python + FastAPI + LangGraph，前端 Next.js。功能包括：Markdown/PDF 笔记的多模态 RAG 问答（BGE-M3 嵌入 + ChromaDB，回答引用原文与笔记原图）、跨会话长期记忆（以可编辑的 Markdown 文件存储）、任务与截止日期管理、基于屏幕截屏 OCR + LLM 判断的主动提醒（Bark 推送、SIP 电话）、语音通话（SenseVoice STT + Faster-Qwen3-TTS）、IMAP/SMTP 邮件处理，以及自然语言生成 HTML/CSS/JS 小程序。运行需 Redis 与 LiveKit Server，至少一个 LLM API Key，可经 Ollama 使用本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模态 RAG：检索笔记并返回原文与图片，图片由 Gemini 多模态模型生成描述
- 长期记忆以 Markdown 文件存储，透明且可手动编辑
- Supervisor 后台进程定期截屏 + OCR + LLM 判断分心，触发推送或来电提醒
- 支持云端 LLM 与通过 Ollama 的本地模型

## 适用场景

- 上传课件和课堂笔记后用自己的资料提问、备考复习
- 管理作业与课程设计截止日期并获得主动提醒
- 开启学习监督，检测分心时接到提醒
- 用自然语言生成番茄钟、计算器等个人小工具

## 场景标签

`AI 助手` `RAG` `Agent 记忆` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L8: **OpenAlfred is an open-source, self-hosted AI study assistant and proactive personal AI agent for students and self
> L61: |个人知识库 / **multimodal RAG**, retrieval-augmented generation, personal knowledge base|检索 Markdown / PDF 笔记，返回文字、来源和笔
> L84: > 后台运行一个 **Supervisor（主管进程）**，定期截屏 + OCR → LLM 判断当前活动是否与任务相关。检测到你在摸鱼，它真的会打电话给你。

## 星数曲线

```mermaid
xychart-beta
    title "codehuang0717/OpenAlfred 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-10", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-02 23 → 2027-01-01 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cdbdd953cd70` · [字段定义](../../DATASET.md)*
