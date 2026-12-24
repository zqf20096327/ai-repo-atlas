# artcc/freelingo

⭐ 391 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/artcc/freelingo) · [官网](https://www.arturocarreterocalvo.com/freelingo) · 组织维护

**给语言学习者的自托管 AI 学习平台：课程、语音对话与间隔重复**

开源、可自托管的语言学习平台，含 A1–C2 结构化课程与 AI 语音/文本导师 Lingu。机制上：入学测验与学习计划调度为确定性算法，课程内容由 LLM 在课程边界内生成；语音练习依赖 TTS（Kokoro/OpenAI/Gemini）与 STT（faster-whisper/OpenAI）；提供 SM-2 间隔重复卡片、50 个语音情景角色扮演与学习游戏。本地语音容器默认需 NVIDIA GPU；AGPL-3.0，另提供商业许可与托管云服务。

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

- AI 导师 Lingu 支持文本与语音对话，用户可控制记忆
- 支持 Ollama/OpenAI/Anthropic/DeepSeek 四种 LLM 后端
- SM-2 间隔重复卡片与 20 种学习语言的 A1–C2 课程
- 50 个日常情景语音角色扮演与语法/词汇练习

## 适用场景

- 自托管一套私人语言学习环境并用本地模型跑语音对话
- 按周数学习计划从 A1 到 C2 系统学一门新语言
- 用语音角色扮演练习旅游、购物、职场等日常情景
- 企业内网部署为团队提供语言培训

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L18: FreeLingo is an open-source language learning platform with a structured A1–C2 curriculum and an AI
> L27: 3. **Practise with Lingu.** Use text and voice tutoring with user-controlled memories. Completed
> L133: - **Speech:** Kokoro-FastAPI, OpenAI, or Gemini TTS; faster-whisper or the OpenAI transcription API for STT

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c8fbc05ef94a` · [字段定义](../../DATASET.md)*
