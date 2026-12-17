# ayameira/nihongo-dojo

⭐ 18 · Python · AGPL-3.0 · 推送 2026-07-13 · [GitHub](https://github.com/ayameira/nihongo-dojo) · [官网](https://nihongo-dojo-ten.vercel.app) · 个人维护

**面向语言学习者的 AI 私教应用：长期记忆练习+Anki 同步**

本地运行的语言练习应用，前端 React、后端 FastAPI。核心机制：流式 AI 对话练习、按语言配置文件区分日语/英语/法语的学习内容，学习者档案记忆目标、弱点与偏好并影响后续练习；从 Anki collection 导入真实在学词汇参与对话，附带语法库（日语 JLPT N5-N1 预置）、TTS 语音播放与 API 成本面板。README 自述为开发者运行的本地应用而非商业成品，需自行配置 Node.js、Python 与 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 学习者长期记忆：目标、兴趣、常见错误入库并影响练习
- Anki 牌组导入向导，练习使用你实际在学的词汇
- Groq、Gemini、OpenRouter 及 OpenAI 兼容多供应商支持与应用内模型选择
- Token 用量与周预算成本面板

## 适用场景

- 已经用 Anki 学日语，想让对话练习用上在学词汇
- 想要一个记住我的目标和弱点的私教
- 日语会话快速开口练习，不用每次自己写 prompt
- 在使用前关心 API 大致成本

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: Nihongo Dojo is a local language practice app with an AI tutor, long-term learner memory, Anki vocabulary sync, gram
> L24: - Groq, Gemini, OpenRouter, and other OpenAI-compatible provider support.
> L52: |Python|3.11 or newer|Runs the FastAPI backend|

## 星数曲线

```mermaid
xychart-beta
    title "ayameira/nihongo-dojo 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-17"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-13 18 → 2026-12-17 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `dceb06d1043c` · [字段定义](../../DATASET.md)*
