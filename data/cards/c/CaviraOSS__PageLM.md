# CaviraOSS/PageLM

⭐ 2,088 · TypeScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/CaviraOSS/PageLM) · 组织维护

**把学习资料转成测验、闪卡、笔记与播客的 AI 教育平台**

开源 AI 教育平台（社区驱动的 NotebookLM 类项目），将上传的学习材料转换成交互式学习资源：Cornell 笔记、间隔重复闪卡、带提示与评分的测验、AI 播客音频、语音转录、作业规划、考试模拟与 AI 辩论练习。支持上下文文档问答（PDF/DOCX/Markdown/TXT），后端 Node.js + LangChain，前端 React/Vite，部署用 Docker Compose；LLM 与 TTS 引擎均可多供应商配置，嵌入支持 JSON 或向量数据库，播客音频依赖 ffmpeg。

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

- 学习资料转测验/闪卡/笔记/AI 播客等多形态资源
- WebSocket 流式实时生成聊天、笔记与播客
- 可配置的多 LLM 供应商与多 TTS 引擎（含本地 Ollama）
- 语音转录将讲座录音转为可检索学习材料

## 适用场景

- 把课件 PDF 变成复习测验和闪卡
- 把课程笔记生成通勤时听的 AI 播客
- 把课堂录音整理成结构化可搜索笔记
- 考前用 ExamLab 模拟考试并获取反馈

## 场景标签

`文档问答` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L7: **An open source AI powered education platform that transforms study materials into interactive learning experiences
> L50: PageLM converts study material into **interactive resources** including quizzes, flashcards, structured notes, and 
> L68: - Google Gemini • OpenAI GPT • Anthropic Claude • xAI Grok • MiniMax • API Route • Ollama (local) • OpenRouter • Re

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/PageLM 星数(近 19 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2068 --> 2089
    line [2069, 2072, 2071, 2074, 2076, 2077, 2078, 2080, 2078, 2082, 2083, 2082, 2084, 2086, 2085, 2087, 2088, 2086, 2088]
```

2026-11-19 2,069 → 2026-12-18 2,088（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9e545650cf61` · [字段定义](../../DATASET.md)*
