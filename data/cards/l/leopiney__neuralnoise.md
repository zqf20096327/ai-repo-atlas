# leopiney/neuralnoise

⭐ 230 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/leopiney/neuralnoise) · 个人维护

**AI 播客工作室：多 agent 从网页/PDF 生成脚本与配音音频**

NeuralNoise 是一个 Python 包，用 AG2 多 agent 协作完成内容分析、脚本撰写与音频生成：内容策展 agent 用 Firecrawl 搜索并挑选来源，媒体描述 agent 读取网页与 PDF 中的图表图像，另有赞助商口播与节目笔记生成。LLM 经 any-llm 路由到 OpenAI、Anthropic、Gemini、Ollama 等提供方；配音默认用 ElevenLabs，也可本机运行 Kokoro 或 Qwen3-TTS（无需 API key）。输出 MP3 携带 ID3 章节标记。安装需 Python 3.11–3.13 与 FFmpeg。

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

- 三种节目格式：双人对话、专家访谈、单叙述者故事
- 媒体描述 agent 读取网页/PDF 中的图像与短视频（每页最多 10 个）
- LLM 经 any-llm 路由，本地配音支持 Kokoro 与 Qwen3-TTS
- MP3 输出内嵌节目笔记与每节章节标记

## 适用场景

- 把网页文章或 PDF 转成可发布的播客节目
- 给一个主题让策展 agent 自动搜资料并选来源
- 在本机用免费 TTS 模型生成配音，不走付费 API
- 手动编辑脚本的片段后重新生成音频

## 场景标签

`多智能体` `语音合成` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L14: NeuralNoise is an AI-powered podcast studio that uses multiple AI agents working together. These agents collaborate
> L18: - 🔍 Content analysis, script generation, and content edition using AG2 agents that hand the work off to each other
> L46: The main objective of NeuralNoise is to create a Python package that simplifies the process of generating AI podcas

## 星数曲线

```mermaid
xychart-beta
    title "leopiney/neuralnoise 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16"]
    y-axis "stars" 227 --> 231
    line [228, 229, 230]
```

2026-12-03 228 → 2026-12-16 230（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `687c96a9c20b` · [字段定义](../../DATASET.md)*
