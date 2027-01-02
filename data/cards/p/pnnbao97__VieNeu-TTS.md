# pnnbao97/VieNeu-TTS

⭐ 4,142 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/pnnbao97/VieNeu-TTS) · [官网](https://www.vieneu.io) · 个人维护

**越南语端侧语音合成模型库：实时 TTS 与即时声音克隆**

提供越南语文本转语音的开源项目，仓库发布 VieNeu-TTS v3 Turbo 与 v3 Nano 两个开源模型。支持 3-8 秒参考音频的即时声音克隆（带自动降噪）、25 个预置音色、48 kHz 音频输出、逐帧流式推理与批处理生成，并提供 LoRA 微调在消费级 GPU 上训练自定义音色。CPU 路径基于 ONNX Runtime 运行（无需 PyTorch），GPU 路径基于 PyTorch 并自动切换。附带 Gradio Web UI、Python SDK（vieneu）及 OpenAI 兼容的流式 API 服务，支持 Docker 部署。项目同时提供 Web API 形式的 v4 版本（闭源、不随仓库发布）。安装方式包括 uv 同步、pip 安装与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3-8 秒参考音频即时声音克隆，自动参考降噪
- 实时流式推理：GPU 首音频 ~115 ms，CPU 可跑 RTF ≈ 0.5
- 25 个预置音色覆盖越南语北部/中部/南部 3 地区口音
- LoRA 微调支持在单块消费级 GPU 上训练自定义音色

## 适用场景

- 将越南语文本合成为 48 kHz 语音，用于有声内容制作
- 用短参考片段克隆特定说话人的声音
- 通过 OpenAI 兼容 API 在应用中接入流式语音合成
- 微调出自己音色的专属 TTS 模型

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L14: **VieNeu-TTS** is the next generation of on-device Vietnamese TTS: **10,000+ hours** of bilingual training, **insta
> L117: ## 📦 2. Using the Python SDK (vieneu)
> L119: The `vieneu` SDK **defaults to VieNeu-TTS v3 Turbo (48 kHz)**. The minimal install is **torch-free**: on CPU every
> L165: An **OpenAI-compatible streaming API** (`POST /v1/audio/speech`, `pcm`/`wav`, chunked or SSE — works with the Open

## 星数曲线

```mermaid
xychart-beta
    title "pnnbao97/VieNeu-TTS 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3651 --> 4186
    line [3695, 3713, 3721, 3738, 3759, 3765, 3786, 3795, 3802, 3805, 3824, 3842, 3851, 3866, 3881, 3907, 3931, 3944, 3967, 3987, 4004, 4015, 4043, 4058, 4118, 4142, 4142]
```

2026-12-03 3,695 → 2027-01-02 4,142（+447）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f18e60a24b6d` · [字段定义](../../DATASET.md)*
