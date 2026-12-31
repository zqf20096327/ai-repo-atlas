# artcc/freelingo

⭐ 414 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/artcc/freelingo) · [官网](https://www.arturocarreterocalvo.com/freelingo) · 组织维护

**自托管开源语言学习平台：AI 导师+语音对话+间隔复习**

FreeLingo 是开源（AGPL-3.0）可自托管的 A1–C2 结构化语言学习平台，内置 AI 导师 Lingu。机制包括：自适应分级测试与确定性排课（4–16 周计划）、在课程大纲边界内由 LLM 生成课程内容、文本/语音辅导与用户可控记忆、50 个语音情景角色扮演、SM-2 间隔重复闪卡与三种学习游戏。架构为 Next.js 前端 + FastAPI 后端，PostgreSQL 16 与 Redis 7 存储，Docker Compose 部署；前端不直接调用 AI/语音服务商。默认本地语音容器需 NVIDIA GPU，CPU 主机需改用云端语音或适配 CPU 推理。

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

- AI 导师 Lingu 支持文本与语音辅导，记忆由用户控制
- 25 种学习语言，各配 A1–C2 课程、分级测试与语法库
- SM-2 闪卡间隔重复与 XP/streak/技能分数进度体系
- LLM 可选 Ollama/OpenAI/Anthropic/DeepSeek，TTS/STT 支持本地或云端

## 适用场景

- 自托管一套不依赖第三方托管的语言学习平台
- 按 CEFR 等级生成个性化学习计划并跟练
- 与 AI 导师做日常情景的语音对话练习
- 用闪卡和间隔重复复习语法与词汇

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L18: FreeLingo is an open-source language learning platform with a structured A1–C2 curriculum and an AI
> L27: 3. **Practise with Lingu.** Use text and voice tutoring with user-controlled memories. Completed

## 星数曲线

```mermaid
xychart-beta
    title "artcc/freelingo 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 319 --> 422
    line [327, 331, 336, 338, 340, 344, 347, 354, 359, 361, 362, 364, 369, 376, 382, 385, 387, 389, 390, 391, 395, 397, 402, 410, 414]
```

2026-12-02 327 → 2026-12-31 414（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c0ffecf09999` · [字段定义](../../DATASET.md)*
