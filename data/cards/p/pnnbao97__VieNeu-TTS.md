# pnnbao97/VieNeu-TTS

⭐ 3,987 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/pnnbao97/VieNeu-TTS) · [官网](https://www.vieneu.io) · 个人维护

**面向越南语使用者的端侧语音合成模型，支持即时声音克隆**

越南语文本转语音（TTS）项目，提供开源的 v3 Turbo 与 v3 Nano 模型及 Python SDK（vieneu）。CPU 路径基于 ONNX Runtime、无需 PyTorch，GPU 上自动切换 PyTorch 并批量推理。支持从 3–8 秒参考片段即时克隆声音、25 个内置预设音色（覆盖越南语三大方言区）、流式输出（首段音频约 115 ms）、批量生成（最大 batch 32）与 LoRA 微调。提供 OpenAI 兼容流式 API、Gradio Web UI 与 Docker 部署。v4 版本为闭源，仅通过商业 API 提供。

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

- 3–8 秒参考片段即时声音克隆，自动参考去噪
- CPU 用 ONNX Runtime 推理（torch-free），GPU 自动切 PyTorch 并批量
- OpenAI 兼容流式 API（POST /v1/audio/speech）+ Docker compose 部署
- 25 个预设音色（北/中/南方言区），支持 LoRA 微调与情感标记（实验性）

## 适用场景

- 把越南语文本转成 48kHz 语音，用于播客或有声内容
- 用少量参考音频克隆指定说话人的声音
- 通过 OpenAI 兼容 API 给应用接入流式 TTS
- 在消费级 GPU 上 LoRA 微调自己的音色

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L14: **VieNeu-TTS** is the next generation of on-device Vietnamese TTS: **10,000+ hours** of bilingual training, **insta
> L35: > - **Instant voice cloning** from a 3–8s clip, with automatic reference denoising.
> L117: The `vieneu` SDK **defaults to VieNeu-TTS v3 Turbo (48 kHz)**. The minimal install is **torch-free**: on CPU every

## 星数曲线

```mermaid
xychart-beta
    title "pnnbao97/VieNeu-TTS 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 3509 --> 4030
    line [3552, 3600, 3624, 3636, 3646, 3656, 3677, 3695, 3713, 3721, 3738, 3759, 3765, 3786, 3795, 3802, 3805, 3824, 3842, 3851, 3866, 3881, 3907, 3931, 3944, 3967, 3987]
```

2026-11-25 3,552 → 2026-12-24 3,987（+435）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9e28b859d97d` · [字段定义](../../DATASET.md)*
