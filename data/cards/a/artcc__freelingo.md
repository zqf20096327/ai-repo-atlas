# artcc/freelingo

⭐ 385 · Python · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/artcc/freelingo) · [官网](https://www.arturocarreterocalvo.com/freelingo) · 组织维护

**自托管 AI 语言学习平台：结构化课程加语音 AI 导师 Lingu**

开源（AGPL-3.0）语言学习平台，含 A1–C2 结构化课程、自适应定级测试、AI 导师 Lingu 的文本与语音对话、SM-2 间隔重复卡片、50 个语音情景角色扮演与学习游戏。Monorepo 架构为 Next.js 前端加 FastAPI 后端，经 Docker Compose 部署，数据层用 PostgreSQL 16 与 Redis 7；LLM 可选 Ollama/OpenAI/Anthropic/DeepSeek，语音提供本地与云端 TTS/STT。官方同时运营托管云服务（免费版加付费订阅），并提供企业私有部署与商业许可。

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

- AI 导师 Lingu 支持文本与语音辅导及可控制的学习记忆
- 20 个学习语言变体，各配 A1–C2 课程、定级测试与语法库
- LLM_PROVIDER 可选 ollama/openai/anthropic/deepseek；TTS/STT 支持本地（Kokoro、faster-whisper）与云端
- SM-2 间隔重复卡片、50 个语音角色扮演与三款学习游戏

## 适用场景

- 自托管一套带 AI 语音导师的语言学习平台
- 按 4/8/12/16 周计划系统学习并跟踪 XP 与进度
- 在本地推理环境下用 Ollama 和本地语音服务练习口语

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L18: FreeLingo is an open-source language learning platform with a structured A1–C2 curriculum and an AI
> L114: - **LLM:** Ollama, OpenAI, Anthropic, or DeepSeek
> L190: - **Language model:** `LLM_PROVIDER` selects `ollama`, `openai`, `anthropic`, or `deepseek`.

## 星数曲线

```mermaid
xychart-beta
    title "artcc/freelingo 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 288 --> 393
    line [296, 298, 302, 305, 312, 319, 325, 326, 327, 328, 327, 331, 336, 338, 340, 344, 347, 354, 359, 361, 362, 364, 369, 376, 382, 385]
```

2026-11-20 296 → 2026-12-19 385（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `48774b61d960` · [字段定义](../../DATASET.md)*
