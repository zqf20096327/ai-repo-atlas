# CaviraOSS/PageLM

⭐ 2,102 · TypeScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/CaviraOSS/PageLM) · [官网](https://pagelm-blond.vercel.app) · 组织维护

**面向学生/教育者：把学习材料转成测验、闪卡、笔记与播客的 AI 平台**

PageLM 是一个开源教育平台，将上传的学习资料（PDF、DOCX、Markdown、TXT）转换为互动式学习资源。功能包括情境聊天、Cornell 笔记自动生成、间隔重复闪卡、带提示与评分的测验、AI 播客音频、语音转录、作业规划、模拟考试与 AI 辩论。技术上采用 Node.js/TypeScript + LangChain 后端与 React 前端，WebSocket 流式输出，支持 JSON 或向量数据库做嵌入检索，Docker Compose 部署。许可为 CaviraOSS Community License，商用需书面许可。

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

- 从上传文档生成测验、闪卡、Cornell 笔记与播客音频
- 支持配置多家 LLM 提供商与本地 Ollama，以及多种 TTS 引擎
- WebSocket 流式聊天、笔记与播客生成
- 支持 JSON（默认）或向量数据库做嵌入与检索

## 适用场景

- 把课件和讲义转成测验与闪卡复习
- 把笔记内容生成播客在路上听
- 把课堂录音转录成结构化学习材料
- 模拟考试并获得反馈

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: **An open source AI powered education platform that transforms study materials into interactive learning experiences
> L52: PageLM converts study material into **interactive resources** including quizzes, flashcards, structured notes, and 

## 星数曲线

```mermaid
xychart-beta
    title "CaviraOSS/PageLM 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2076 --> 2102
    line [2080, 2078, 2082, 2083, 2082, 2084, 2086, 2085, 2087, 2088, 2086, 2088, 2089, 2090, 2091, 2090, 2089, 2090, 2092, 2094, 2098, 2100, 2100]
```

2026-12-04 2,080 → 2027-01-02 2,100（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0208ca3348d0` · [字段定义](../../DATASET.md)*
