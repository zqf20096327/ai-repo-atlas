# mdyaseen28/NeoASK

⭐ 3 · JavaScript · 推送 2026-12-14 · [GitHub](https://github.com/mdyaseen28/NeoASK) · 个人维护

**视频/音频转写并构建 RAG 问答的知识助手**

基于 FastAPI 与 LangChain（LCEL）的生成式 AI 应用：用户提交 YouTube URL 或本地媒体文件，系统经 Whisper（英文）或 Sarvam AI（Hinglish）转写后，用 Gemini 2.5 Flash 生成标题、摘要、行动项、关键决策与未决问题，并以 all-MiniLM-L6-v2 嵌入存入 ChromaDB 实现语义检索与基于转写上下文的问答。面向需要从会议、课程、播客、访谈等媒体中提取知识的用户。限制：仅支持本地运行、无用户认证、RAG 链不持久化、依赖外部 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双转写引擎：Whisper（英文）与 Sarvam AI（Hinglish）按语言选择
- LCEL 自定义 RAG 管线：分块、相似度检索、Top-K=4、限定上下文作答
- Gemini 驱动的摘要、标题生成与洞察抽取（行动项/决策/未决问题）
- REST API 与 Web 界面，支持 8 种媒体格式、500 MB 上传

## 适用场景

- 会议记录的摘要、行动项与决策追踪
- 对课程、讲座视频进行提问式学习
- 播客与访谈内容的转写与知识抽取

## 场景标签

`RAG` `语音识别` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: NeoASK is an end-to-end Generative AI application that transforms video and audio content into searchable knowledge 
> L14: - **Retrieval-Augmented Generation:** Ask natural language questions based on processed transcripts.
> L100: - FFmpeg installed and available in the system PATH

## 星数曲线

```mermaid
xychart-beta
    title "mdyaseen28/NeoASK 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6f1d41093017` · [字段定义](../../DATASET.md)*
