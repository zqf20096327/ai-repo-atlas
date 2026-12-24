# CaviraOSS/PageLM

⭐ 2,089 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/CaviraOSS/PageLM) · 组织维护

**开源自托管学习平台：把学习资料转成测验/闪卡/播客**

PageLM 是一个开源 AI 教育平台，将上传的学习材料转换为测验、闪卡、康奈尔笔记、AI 播客等交互式学习资源，并支持文档问答、语音转写、作业规划、考试模拟与 AI 辩论。后端为 Node.js/TypeScript 与 LangChain，前端 React/Vite，通过环境变量配置 LLM 与 TTS 供应商。需自备 API key 或本地 Ollama；播客音频需 ffmpeg。采用社区许可，商用需书面许可。面向学生、教师与研究人员，可本地部署或 Docker 部署。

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

- 测验、闪卡、康奈尔笔记、AI 播客等多种学习资源生成
- 多 LLM 供应商与多 TTS 引擎可配置，支持 Ollama 本地运行
- WebSocket 流式输出，JSON 或向量数据库存储嵌入
- 支持 PDF/DOCX/Markdown/TXT 文档上传与上下文问答

## 适用场景

- 把课件和讲义转成测验与闪卡复习
- 把笔记和主题生成学习播客随身听
- 把课堂录音转写成结构化学习资料
- 模拟考试并获取反馈

## 场景标签

`文档问答` `知识库管理` `语音识别` · 领域:知识与检索

## 证据(README 行号)

> L7: **An open source AI powered education platform that transforms study materials into interactive learning experiences
> L50: PageLM converts study material into **interactive resources** including quizzes, flashcards, structured notes, and 

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/PageLM 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2069 --> 2093
    line [2071, 2074, 2076, 2077, 2078, 2080, 2078, 2082, 2083, 2082, 2084, 2086, 2085, 2087, 2088, 2086, 2088, 2089, 2090, 2091, 2090, 2089]
```

2026-11-25 2,071 → 2026-12-24 2,089（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `7da4f4f05870` · [字段定义](../../DATASET.md)*
