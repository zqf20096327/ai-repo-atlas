# artcc/freelingo

⭐ 402 · Python · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/artcc/freelingo) · [官网](https://www.arturocarreterocalvo.com/freelingo) · 组织维护

**自托管 AI 语言学习平台：AI 导师、语音对话与间隔复习**

以 Next.js 前端 + FastAPI 后端的单体仓库实现的语言学习平台，自带 A1–C2 结构化课程、自适应分级测验与 4–16 周学习计划。核心 AI 功能包括语音/文本导师 Lingu、AI 生成课程内容、50 个语音情景角色扮演、发音练习，以及 SM-2 闪卡与间隔复习。支持 20 种学习语言，LLM 可选 Ollama 本地运行或 OpenAI/Anthropic/DeepSeek 云端；TTS/STT 支持本地或云服务。部署走 Docker Compose，默认本地语音服务需 NVIDIA GPU。AGPL-3.0 开源，另有商业许可与托管云服务。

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

- AI 导师 Lingu 支持文本与语音对话，含用户可控记忆
- SM-2 闪卡与间隔复习，附 XP/连续打卡等进度追踪
- LLM 支持 Ollama 本地或 OpenAI/Anthropic/DeepSeek
- 20 种语言的 A1–C2 课程与分级测验

## 适用场景

- 在家自托管一套私人语言学习平台
- 不用云 API、用本地 Ollama 学习外语
- 企业内部私有化部署语言培训工具

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L18: FreeLingo is an open-source language learning platform with a structured A1–C2 curriculum and an AI
> L100: The monorepo combines a **Next.js frontend** and a **FastAPI backend**, deployed with Docker Compose.
> L132: - **LLM:** Ollama, OpenAI, Anthropic, or DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "artcc/freelingo 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 319 --> 404
    line [326, 327, 328, 327, 331, 336, 338, 340, 344, 347, 354, 359, 361, 362, 364, 369, 376, 382, 385, 387, 389, 390, 391, 395, 397]
```

2026-11-28 326 → 2026-12-27 397（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9cfc51827c4d` · [字段定义](../../DATASET.md)*
