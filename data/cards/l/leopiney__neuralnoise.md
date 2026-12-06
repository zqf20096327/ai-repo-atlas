# leopiney/neuralnoise

⭐ 228 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/leopiney/neuralnoise) · 个人维护

**给创作者/开发者：多 agent 协作生成播客脚本与音频**

Python 包形式的 AI 播客工作室：多个 AG2 agent 分工协作，完成选题检索、内容分析、分节规划、对话脚本撰写、审改、广告口播与节目笔记（标题、描述、章节、要点、标签）。LLM 经 any-llm 路由，支持 OpenAI、Anthropic、Gemini、Ollama 等多家；语音用 ElevenLabs TTS 合成，音频处理用 pydub。脚本以 JSON 保存，可手动编辑片段后仅重生成改动部分。需 Python 3.11-3.13 与 FFmpeg，配置通过 nn init 交互生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个分工 agent：选题检索、分析、规划、写作、审改、广告、节目笔记
- 经 any-llm 路由任意 LLM（OpenAI/Anthropic/Gemini/Ollama 等）
- ElevenLabs 语音合成，支持 voice_id、voice_model 与声音参数配置
- 脚本 JSON 可手动编辑，重新生成时保留未改动音频片段

## 适用场景

- 把网页文章、PDF 或 YouTube 视频转成播客节目
- 给一个话题让 curator 自动检索并挑选来源生成节目
- 本地编辑生成脚本的片段后增量重生成播客

## 场景标签

`多智能体` `AI 写作` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L14: NeuralNoise is an AI-powered podcast studio that uses multiple AI agents working together. These agents collaborate
> L22: - 🔀 Any LLM: the agents' models are routed through any-llm, so they can run on OpenAI, Anthropic, Gemini, Ollama an
> L42: The main objective of NeuralNoise is to create a Python package that simplifies the process of generating AI podcas

## 星数曲线

```mermaid
xychart-beta
    title "leopiney/neuralnoise 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-06"]
    y-axis "stars" 227 --> 229
    line [228, 228]
```

2026-12-03 228 → 2026-12-06 228（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b67b679e8b11` · [字段定义](../../DATASET.md)*
