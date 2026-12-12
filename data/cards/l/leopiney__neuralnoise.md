# leopiney/neuralnoise

⭐ 229 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/leopiney/neuralnoise) · 个人维护

**多 AI Agent 协作的播客生成工作室：从内容到音频**

Python 包，多个 AG2 Agent 分工协作完成播客制作：Content curator 用 Firecrawl 搜索选题来源，Media describer 解读网页图片与短视频，summarizer/analyzer/writer/editor 链式生成并审校脚本，Sponsors 写广告段，Post producer 生成 show notes。脚本经 ElevenLabs TTS 合成语音，pydub 处理音频；LLM 经 any-llm 路由，支持 OpenAI、Anthropic、Gemini、Ollama 等。需 Python 3.11-3.13 与 FFmpeg，脚本 JSON 可手动编辑后按段落增量重生成。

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

- 9 个 Agent 分工：选题、媒体描述、摘要、脚本撰写/审校、广告、show notes
- LLM 经 any-llm 路由，OpenAI/Anthropic/Gemini/Ollama 开箱即用
- Media describer 每页最多描述 10 张图片/视频（视频抽 6 帧）
- 脚本 JSON 手动编辑后仅重处理改动段落

## 适用场景

- 把网页文章、PDF、YouTube 视频转成播客节目
- 给一个话题自动搜集来源并生成一期节目
- 编辑生成脚本后只重生成改动部分

## 场景标签

`语音合成` `多智能体` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L14: NeuralNoise is an AI-powered podcast studio that uses multiple AI agents working together. These agents collaborate
> L23: - 🔀 Any LLM: the agents' models are routed through any-llm, so they can run on OpenAI, Anthropic, Gemini, Ollama an
> L44: The main objective of NeuralNoise is to create a Python package that simplifies the process of generating AI podcas

## 星数曲线

```mermaid
xychart-beta
    title "leopiney/neuralnoise 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12"]
    y-axis "stars" 227 --> 230
    line [228, 229, 229]
```

2026-12-03 228 → 2026-12-12 229（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7d4142cf1d7e` · [字段定义](../../DATASET.md)*
