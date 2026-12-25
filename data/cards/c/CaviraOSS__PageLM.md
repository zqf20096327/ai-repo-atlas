# CaviraOSS/PageLM

⭐ 2,090 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/CaviraOSS/PageLM) · 组织维护

**开源 AI 教育平台：把学习材料变成测验、卡片、笔记与播客**

受 NotebookLM 启发的开源教育平台，将上传的学习材料（PDF/DOCX/Markdown/TXT）转换为测验、间隔重复闪卡、Cornell 笔记、AI 播客、语音转写、作业规划、考试模拟与 AI 辩论陪练等交互资源，面向学生、教师和研究者。后端 Node.js/TypeScript + LangChain，前端 React，WebSocket 流式输出生成内容。支持多 LLM 提供商与多种 TTS 引擎。许可为 CaviraOSS Community License：个人与教育用途免费，商用需事先书面许可；需要 Node.js v21.18+ 与 ffmpeg。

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

- 测验/闪卡/结构化笔记/AI 播客/语音转写/考试模拟/AI 辩论等学习工具
- 支持多 LLM 提供商（Gemini/GPT/Claude/Grok/Ollama 本地等）与多 TTS 引擎
- WebSocket 流式生成，JSON 或向量数据库存储嵌入
- Docker Compose 一键开发/生产部署

## 适用场景

- 把课程讲义和 PDF 自动整理成复习笔记与闪卡
- 为考试生成模拟测验并获得反馈
- 把学习笔记转换成可收听的 AI 播客
- 将讲座录音转写成可检索的学习材料

## 场景标签

`知识库管理` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: **An open source AI powered education platform that transforms study materials into interactive learning experiences
> L50: PageLM converts study material into **interactive resources** including quizzes, flashcards, structured notes, and 
> L86: |**Backend**|Node.js, TypeScript, LangChain, Langraph|
> L187: Licensed under the **CaviraOSS Community License**.

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/PageLM 星数(近 22 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2073 --> 2092
    line [2074, 2076, 2077, 2078, 2080, 2078, 2082, 2083, 2082, 2084, 2086, 2085, 2087, 2088, 2086, 2088, 2089, 2090, 2091, 2090, 2089, 2090]
```

2026-11-26 2,074 → 2026-12-25 2,090（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1ec5e57c7483` · [字段定义](../../DATASET.md)*
