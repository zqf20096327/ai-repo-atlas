# davidedadde/apprendimy

⭐ 10 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/davidedadde/apprendimy) · [官网](https://apprendimy.vercel.app) · 个人维护

**开源 AI 学习平台：把一个提示词变成带视频、测验和 AI 导师的课程**

基于 Next.js 15 的自学平台：用户描述想学的内容后，Intake agent 收集水平与目标，检索 YouTube 与网页，生成快速/均衡/深入三种学习计划。每课整合视频播放器、字幕、转录、摘要、测验、闪卡与可对话的 AI 导师；模型给出的视频 ID 会与搜索结果核对，未知 ID 被替换。支持 BYOK（加密存储用户 API 密钥）、速率限制时切换模型、导出 PDF/DOCX/PPTX，并提供 @apprendimy/byok 与 @apprendimy/study-planner 两个 npm 包供其他项目复用。界面目前为意大利语，需 Node.js 22、Neon Postgres 与 Groq API key。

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

- 三种深度的学习计划生成，模型不可用时直接从搜索结果构建计划
- AI 导师携带当前课程与课时上下文，支持附件对话
- 视频 ID 与搜索结果核对替换，保证真实视频来源
- @apprendimy/byok 与 @apprendimy/study-planner 包可复用

## 适用场景

- 用一个提示词为想学的主题生成结构化课程
- 在课程上下文中与 AI 导师答疑练习
- 导出课程摘要为 PDF/DOCX/PPTX 讲义

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L9: Apprendimy is an open source study platform that turns a prompt into a structured
> L14: a video player, transcript, summary, quizzes and an AI tutor that knows what you
> L56: |AI|Vercel AI SDK with models hosted on Groq|

## 星数曲线

```mermaid
xychart-beta
    title "davidedadde/apprendimy 星数(近 4 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 9 --> 12
    line [10, 11, 10, 10]
```

2026-12-24 10 → 2026-12-27 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `48772044bd29` · [字段定义](../../DATASET.md)*
