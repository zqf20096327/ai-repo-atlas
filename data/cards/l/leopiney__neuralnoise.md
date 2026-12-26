# leopiney/neuralnoise

⭐ 231 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/leopiney/neuralnoise) · 个人维护

**多 AI agent 协作的播客制作工具：从素材生成脚本与音频**

以 Python 包和 `nn` 命令行提供：多个 AG2 agent 分工完成网页/PDF/YouTube 素材的内容分析（含图文与图表描述）、脚本撰写、编辑与广告口播，再经所选 TTS 引擎（ElevenLabs 云端，或本机 Kokoro/Qwen3-TTS）合成音频，输出带章节与 show notes 的 MP3/WAV。需 Python 3.11–3.13 与 FFmpeg，LLM 与语音 provider 经 `nn init` 配置，语音类本地引擎以可选 extra 安装。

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

- 三种节目格式：双主持对话、专家访谈、单叙述者故事
- Content curator 按主题联网检索并挑选最多三个来源
- Media describer 读取页面/PDF 中的图片与短视频并生成图注
- 本地 TTS 支持 Kokoro 与 Qwen3-TTS，无需 API key

## 适用场景

- 把网页文章或论文转成一集播客
- 给自己主持的节目自动生成脚本与音频初版
- 为 MP3 输出附带章节标记与 show notes 用于播客托管

## 场景标签

`语音合成` `AI 写作` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L14: NeuralNoise is an AI-powered podcast studio that uses multiple AI agents working together. These agents collaborate
> L18: - 🔍 Content analysis, script generation, and content edition using AG2 agents that hand the work off to each other
> L46: The main objective of NeuralNoise is to create a Python package that simplifies the process of generating AI podcas

## 星数曲线

```mermaid
xychart-beta
    title "leopiney/neuralnoise 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-25", "2026-12-26"]
    y-axis "stars" 227 --> 232
    line [228, 229, 230, 231, 231]
```

2026-12-03 228 → 2026-12-26 231（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `59140f6ae047` · [字段定义](../../DATASET.md)*
