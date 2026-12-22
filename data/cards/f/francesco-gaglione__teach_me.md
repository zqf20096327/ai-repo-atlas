# francesco-gaglione/teach_me

⭐ 4 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/francesco-gaglione/teach_me) · 个人维护

**自托管 AI 家教：协商学习目标并生成 Android 课程与复习**

自托管的多用户学习应用：tutor 先访谈用户已有基础与学习意图，提出可编辑的 mission 与成功标准；researcher agent 收集网页或用户上传的 PDF 来源，课程以 Server-Driven UI 渲染为原生 Android 界面，包含测验、填空、闪卡与引用；已掌握内容进入基于证据的学习记录并按 FSRS-7 安排间隔复习。后端为 Rust/axum + SQLite，Docker 部署；每个 agent 有独立评测套件；语音朗读与听写使用自托管 Qwen3-TTS 和 faster-whisper；每个用户需自带 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 访谈→mission→研究→课程→复习的完整学习流程，多 agent 分工（interviewer/researcher/planner/generator/grader 等）
- 课程以 SDUI 渲染为原生 Android 界面，含练习、解释性反馈、词汇表与引用
- FSRS-7 间隔复习，权重按用户自身作答调优；技能等级由固定规则从证据计算而非模型生成
- 自托管多用户，API key 加密存储；朗读与听写均有自托管引擎（Qwen3-TTS、faster-whisper）

## 适用场景

- 自建服务器上的个人 AI 家教，学习任意主题并长期巩固
- 上传自己的 PDF 资料，让课程引用这些来源
- 多用户家庭/团队共用一个学习服务，各自带 API key
- 在平板上通过手写、高亮与朗读交互完成课程与复习

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Your own AI tutor that agrees on a goal with you, writes the lessons and makes sure you remember them.**
> L13: Pick a topic, any topic. A tutor interviews you about what you already know and why you want to learn it, proposes 
> L15: It runs on your own server, supports several users, and each user brings their own LLM API key.

## 星数曲线

```mermaid
xychart-beta
    title "francesco-gaglione/teach_me 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-14 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `676761c10bb4` · [字段定义](../../DATASET.md)*
