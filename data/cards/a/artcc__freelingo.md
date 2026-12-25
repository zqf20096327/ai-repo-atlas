# artcc/freelingo

⭐ 391 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/artcc/freelingo) · [官网](https://www.arturocarreterocalvo.com/freelingo) · 组织维护

**自托管 AI 语言学习平台：结构化课程配 AI 语音导师 Lingu**

开源自托管语言学习平台，含 A1–C2 结构化课程与 AI 导师 Lingu。用户先做自适应定级测验，系统按语言、级别与 4–16 周时长生成学习计划，课程内容由 LLM 在课程边界内生成。核心机制包括文本与语音辅导（带用户可控记忆）、SM-2 间隔重复闪卡、50 个语音情景角色扮演、三种学习游戏、进度/技能分数面板。monorepo 架构：Next.js 前端 + FastAPI 后端，PostgreSQL 16 + Redis 7，Docker Compose 部署。语音功能默认需 NVIDIA GPU；另有托管云服务（freemium 订阅）与 iOS 应用。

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

- A1–C2 结构化课程 + 自适应定级测验，支持 20 种学习语言变体
- AI 导师 Lingu 提供文本与语音辅导，含用户可控记忆
- SM-2 间隔重复闪卡与 50 个语音情景角色扮演
- LLM（Ollama/OpenAI/Anthropic/DeepSeek）与 TTS/STT 本地或云端可选

## 适用场景

- 自托管搭建私人语言学习平台，按 4–16 周计划学习
- 用语音与 AI 导师练习对话和情景角色扮演
- 用闪卡与间隔重复管理词汇记忆
- 企业私有化部署并定制白标版本

## 场景标签

 · 领域:教育科技/语言学习

## 证据(README 行号)

> L18: FreeLingo is an open-source language learning platform with a structured A1–C2 curriculum and an AI
> L103: - **Backend:** business logic, authentication, persistence, and all LLM, TTS, and STT integrations.
> L132: - **LLM:** Ollama, OpenAI, Anthropic, or DeepSeek

## 星数曲线

```mermaid
xychart-beta
    title "artcc/freelingo 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 312 --> 398
    line [319, 325, 326, 327, 328, 327, 331, 336, 338, 340, 344, 347, 354, 359, 361, 362, 364, 369, 376, 382, 385, 387, 389, 390, 391, 391]
```

2026-11-26 319 → 2026-12-25 391（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0b783c3292bb` · [字段定义](../../DATASET.md)*
