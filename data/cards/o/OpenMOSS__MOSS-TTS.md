# OpenMOSS/MOSS-TTS

⭐ 4,387 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/OpenMOSS/MOSS-TTS) · [官网](https://www.moss-ai.com/models/moss-tts) · 组织维护 · 中文 README

**开源语音/声音生成模型家族：长语音、对话、音色设计与流式 TTS**

来自 MOSS AI 与 OpenMOSS 的开源语音与声音生成模型家族，包含 MOSS-TTS、MOSS-TTSD、MOSS-VoiceGenerator、MOSS-TTS-Realtime、MOSS-SoundEffect 等多个模型，覆盖长篇语音生成、多说话人对话、零样本音色克隆、文本提示音色设计、环境音效生成与低延迟流式合成。基于 MossTTSDelay、MossTTSLocal、MossTTSRealtime 三种架构，权重发布于 Hugging Face 与 ModelScope，v1.5 版本支持 31 种语言，提供微调教程与多种推理后端（SGLang、vLLM-Omni、llama.cpp、mlx-audio）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 五种模型分工：长语音、多说话人对话、音色设计、实时流式 TTS、音效生成
- MOSS-TTS-v1.5 支持 31 种语言与 [pause X.Ys] 显式停顿控制
- 提供 llama.cpp + ONNX Runtime 的 PyTorch-free 推理与 GGUF 量化权重
- MOSS-TTS-Realtime TTFB 达 180 ms，面向多轮语音 agent

## 适用场景

- 生成几十分钟稳定的长篇旁白与播客配音
- 为语音 agent 搭配低延迟流式 TTS
- 从文本提示直接设计音色，无需参考音频
- 为影片、游戏生成环境音效

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L20: MOSS‑TTS Family is an open‑source **speech and sound generation model family** from MOSS AI and OpenMOSS. It is des
> L67: When a single piece of audio needs to **sound like a real person**, **pronounce every word accurately**, **switch s
> L69: - **MOSS‑TTS**: The flagship production model featuring high fidelity and optimal zero-shot voice cloning. It suppo

## 星数曲线

```mermaid
xychart-beta
    title "OpenMOSS/MOSS-TTS 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 4230 --> 4401
    line [4257, 4259, 4264, 4270, 4271, 4277, 4244, 4308, 4314, 4320, 4324, 4325, 4327, 4330, 4338, 4342, 4347, 4351, 4355, 4356, 4360, 4362, 4369, 4376, 4383, 4385, 4387]
```

2026-10-28 4,257 → 2026-11-30 4,387（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `21b09975e8d6` · [字段定义](../../DATASET.md)*
