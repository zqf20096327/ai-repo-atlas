# CaviraOSS/PageLM

⭐ 2,098 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/CaviraOSS/PageLM) · 组织维护

**面向学生/教育者，把学习资料转化为测验、卡片、笔记和播客**

开源教育平台，将上传的学习材料（PDF、DOCX、Markdown、TXT）转换为测验、间隔重复卡片、Cornell 笔记和播客等学习资源；另提供文档对话、语音转写、作业规划、考试模拟、AI 辩论与学习伴侣功能。技术栈为 Node.js/TypeScript + LangChain 后端与 React 前端，通过环境变量配置 LLM 与 TTS 引擎，支持多提供商接入和本地模型。许可为自定义 Community License，个人与教育用途免费，商用需书面许可。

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

- 学习资料一键生成测验、卡片、笔记与播客
- 多 LLM 提供商可配置，含 Ollama 本地模型
- WebSocket 流式实时生成聊天、笔记与播客
- 语音转写讲座录音并整理为可检索材料

## 适用场景

- 把课件 PDF 转成带解析的练习测验和复习卡片
- 将课程笔记生成双人播客音频随身听
- 转写课堂录音并整理成结构化复习资料
- 考试前用模拟考试功能做自测并获取反馈

## 场景标签

`RAG` `文档问答` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L52: PageLM converts study material into **interactive resources** including quizzes, flashcards, structured notes, and 
> L53: The platform provides a modern interface for students, educators, and researchers to **enhance learning efficiency*
> L70: - Google Gemini • OpenAI GPT • Anthropic Claude • xAI Grok • MiniMax • API Route • Ollama (local) • OpenRouter • Re

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/PageLM 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2075 --> 2100
    line [2077, 2078, 2080, 2078, 2082, 2083, 2082, 2084, 2086, 2085, 2087, 2088, 2086, 2088, 2089, 2090, 2091, 2090, 2089, 2090, 2092, 2094, 2098, 2098]
```

2026-12-02 2,077 → 2026-12-31 2,098（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fa9b9684e27b` · [字段定义](../../DATASET.md)*
