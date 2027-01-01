# artcc/freelingo

⭐ 418 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/artcc/freelingo) · [官网](https://www.arturocarreterocalvo.com/freelingo) · 组织维护

**自托管 AI 语言学习平台：A1–C2 课程与语音 AI 导师**

开源语言学习平台，含结构化 A1–C2 课程、自适应定级测验、按 4–16 周排期的学习计划，以及 AI 语音/文本导师 Lingu。课程内容由 LLM 在课程边界内生成，附带 SM-2 间隔重复卡片、50 个语音情景角色扮演、语法练习与学习游戏，支持 25 种学习语言。Next.js 前端 + FastAPI 后端，Docker Compose 部署，数据存 PostgreSQL 与 Redis。自托管版为 AGPL-3.0，另提供商业许可与托管云服务；本地语音容器需 NVIDIA GPU。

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

- AI 导师 Lingu 支持文本与语音对话，用户可控记忆
- SM-2 间隔重复闪卡与语法/词汇/听力/口语练习
- 50 个日常情景语音角色扮演与 3 种学习游戏
- 25 种学习语言，各配 A1–C2 课程与定级测验

## 适用场景

- 按结构化课程计划系统学一门新语言
- 与 AI 导师做语音对话练习口语
- 用闪卡与间隔重复复习词汇
- 企业内网自建语言学习平台

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L18: FreeLingo is an open-source language learning platform with a structured A1–C2 curriculum and an AI
> L106: - **Backend:** business logic, authentication, persistence, and all LLM, TTS, and STT integrations.
> L213: - **Language model:** `LLM_PROVIDER` selects `ollama`, `openai`, `anthropic`, or `deepseek`.

## 星数曲线

```mermaid
xychart-beta
    title "artcc/freelingo 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 323 --> 426
    line [331, 336, 338, 340, 344, 347, 354, 359, 361, 362, 364, 369, 376, 382, 385, 387, 389, 390, 391, 395, 397, 402, 410, 414, 418]
```

2026-12-03 331 → 2027-01-01 418（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `c637bdd75e7d` · [字段定义](../../DATASET.md)*
