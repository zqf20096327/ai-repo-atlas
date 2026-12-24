# artcc/freelingo

⭐ 391 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/artcc/freelingo) · [官网](https://www.arturocarreterocalvo.com/freelingo) · 组织维护

**自托管 AI 语言学习平台：CEFR 课程计划加语音 AI 导师**

开源、可自托管的语言学习平台，内置 A1–C2 结构化课程与 AI 导师 Lingu。核心机制：自适应定级测验确定起点（评分与计划排期为确定性逻辑），按 4/8/12/16 周生成学习计划，课程内容在课程边界内由 LLM 生成；提供文本与语音对话导师、SM-2 间隔重复闪卡、50 个语音情景角色扮演、语言学习游戏与进度看板。技术栈为 Next.js + FastAPI，LLM 可选本地 Ollama 或云 API；自托管版采用 AGPL-3.0，另有云服务与商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 导师 Lingu 支持文本与语音对话及用户可控记忆
- A1–C2 课程覆盖 20 种学习语言变体，含定级测验与分级测试
- LLM 后端可选 Ollama 本地运行或 OpenAI/Anthropic/DeepSeek
- SM-2 闪卡间隔重复与 XP/连胜等进度追踪机制

## 适用场景

- 自建一套不依赖第三方的语言学习环境
- 用本地 Ollama 模型做隐私可控的口语对话练习
- 按周计划系统学习一门语言并配合闪卡复习
- 为企业部署私有化或多语言学习实例

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L18: FreeLingo is an open-source language learning platform with a structured A1–C2 curriculum and an AI
> L85: - **Backend:** business logic, authentication, persistence, and all LLM, TTS, and STT integrations.
> L190: - **Language model:** `LLM_PROVIDER` selects `ollama`, `openai`, `anthropic`, or `deepseek`.

## 星数曲线

```mermaid
xychart-beta
    title "artcc/freelingo 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 305 --> 398
    line [312, 319, 325, 326, 327, 328, 327, 331, 336, 338, 340, 344, 347, 354, 359, 361, 362, 364, 369, 376, 382, 385, 387, 389, 390, 391]
```

2026-11-25 312 → 2026-12-24 391（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1bc289d05b2d` · [字段定义](../../DATASET.md)*
