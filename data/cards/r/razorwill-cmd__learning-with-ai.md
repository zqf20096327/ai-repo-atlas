# razorwill-cmd/learning-with-ai

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/razorwill-cmd/learning-with-ai) · [官网](https://careful-robin-champagne-fixed.trycloudflare.com) · 个人维护

**自托管 AI 学习平台：把主题/PDF/视频转成交互课程**

以 Docker Compose 自托管的学习平台，从主题、PDF、Word、网页或 YouTube 视频生成结构化课程，提供 AI 导师对话、测验考试、间隔复习、闪卡、知识图谱与遗忘曲线分析等学习功能；含双主持人播客、Kokoro 语音朗读、Python/JavaScript 代码运行器、社区讨论、WebRTC 直播会议，以及面向机构部署的班级分析、SCORM 导入导出、OIDC/SSO 与白标品牌。AI 生成依赖外部模型服务，可选本地语音与深度效果等离线服务；语音等媒体功能取决于可选服务与浏览器支持。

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

- 从主题或 PDF/Word/网页/YouTube 字幕生成课程，最多 40 个模块可编辑重排
- AI 导师跨会话记忆目标与偏好，支持 Test Out 诊断跳过已会内容
- 间隔复习、薄弱点定位、知识图谱与 Anki CSV 导入导出
- 机构版提供 SCORM 1.2/2004、xAPI、OIDC/SSO 与每日 AI 花费限额

## 适用场景

- 把教材或长视频转成带测验与复习计划的自学课程
- 通过导师对话和模拟面试练习巩固知识点
- 机构内自托管部署课程并管理学员进度与成绩册

## 场景标签

`知识图谱` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Build a course from a topic, PDF, or YouTube video. Listen to lessons, run code, and review the concepts you missed.
> L7: **Self-host with Docker Compose. Choose Claude, OpenAI, Gemini, or local Ollama.**
> L29: |AI-generated courses, source imports, talking teachers|Quizzes, projects, code labs, roleplay|Spaced reviews, flas

## 星数曲线

```mermaid
xychart-beta
    title "razorwill-cmd/learning-with-ai 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `fea2ec7dd6f5` · [字段定义](../../DATASET.md)*
