# artcc/freelingo

⭐ 369 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/artcc/freelingo) · [官网](https://www.arturocarreterocalvo.com/freelingo) · 个人维护

**自托管 AI 语言学习平台：A1–C2 课程计划与语音 AI 导师 Lingu**

开源语言学习平台，包含结构化 A1–C2 课程、自适应分级测试、SM-2 间隔重复闪卡、语法练习库、50 个日常场景语音角色扮演及三个学习游戏。AI 导师 Lingu 支持文字与语音对话，课程内容由 LLM 在课程边界内生成。架构为 Next.js 前端 + FastAPI 后端，Docker Compose 部署，存储用 PostgreSQL 16 与 Redis 7。LLM 可选 Ollama 本地或云端 API；TTS/STT 支持本地（Kokoro、faster-whisper，默认需 NVIDIA GPU）或云服务。自托管版 AGPL-3.0，另有托管云服务与商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- A1–C2 结构化课程与 4/8/12/16 周学习计划，含自适应分级测试
- AI 导师 Lingu 的文字/语音对话，支持用户可控记忆
- SM-2 闪卡间隔重复与 50 个语音角色扮演场景
- 支持 20 种学习语言变体，各语言独立进度与课程

## 适用场景

- 自托管一套不依赖第三方账号的语言学习平台
- 用本地 Ollama 模型离线练习口语对话
- 按 CEFR 等级制定多周学习计划并跟踪进度

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: FreeLingo is an open-source language learning platform with a structured A1–C2 curriculum and an AI
> L19: tutor, **Lingu**. Use the managed service or run the application on your own infrastructure.
> L114: - **LLM:** Ollama, OpenAI, Anthropic, or DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "artcc/freelingo 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 279 --> 377
    line [287, 290, 292, 296, 298, 302, 305, 312, 319, 325, 326, 327, 328, 327, 331, 336, 338, 340, 344, 347, 354, 359, 361, 362, 364, 369]
```

2026-11-17 287 → 2026-12-16 369（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `30324c9979b6` · [字段定义](../../DATASET.md)*
