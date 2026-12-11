# CaviraOSS/PageLM

⭐ 2,084 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/CaviraOSS/PageLM) · 组织维护

**把学习资料转为测验、闪卡、笔记与播客的开源教育平台**

PageLM 是一个开源教育平台，将上传的学习材料（PDF、DOCX、Markdown、TXT）转换为测验、闪卡、Cornell 式笔记、播客音频等互动学习资源，并提供文档上下文聊天、语音转录、作业规划、模拟考试、AI 辩论与个性化学习助手功能。后端为 Node.js/TypeScript 与 LangChain/Langraph，前端为 React，支持 WebSocket 流式输出与多 LLM/TTS 提供方可配置接入。部署需 Node.js v21.18+，播客音频需 ffmpeg，许可为 CaviraOSS Community License，商业使用需事先书面许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将学习资料转换为测验、闪卡、结构化笔记与播客
- 支持多 LLM 提供方（Gemini/GPT/Claude/Grok/Ollama 本地等）与多种 TTS 引擎
- WebSocket 流式输出，JSON 或向量数据库存储嵌入与检索
- 语音转录、作业规划、模拟考试、AI 辩论等学习工具

## 适用场景

- 把上传的课程讲义和文献生成测验与闪卡用于复习
- 将课堂录音转录整理成可检索的学习材料
- 把笔记转换为播客音频在通勤时学习
- 考前用模拟考试功能练习并获取反馈

## 场景标签

`语音合成` `RAG` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L7: **An open source AI powered education platform that transforms study materials into interactive learning experiences
> L50: PageLM converts study material into **interactive resources** including quizzes, flashcards, structured notes, and 
> L68: - Google Gemini • OpenAI GPT • Anthropic Claude • xAI Grok • MiniMax • API Route • Ollama (local) • OpenRouter • Re

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/PageLM 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2064 --> 2085
    line [2065, 2066, 2069, 2072, 2071, 2074, 2076, 2077, 2078, 2080, 2078, 2082, 2083, 2082, 2084, 2084]
```

2026-11-12 2,065 → 2026-12-11 2,084（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `6bd83c0d4830` · [字段定义](../../DATASET.md)*
