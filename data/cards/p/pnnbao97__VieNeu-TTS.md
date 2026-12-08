# pnnbao97/VieNeu-TTS

⭐ 3,759 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/pnnbao97/VieNeu-TTS) · [官网](https://www.vieneu.io) · 个人维护

**面向越南语场景的端侧 TTS：即时声音克隆与实时合成**

开源的越南语文本转语音工具，基于约 10,000 小时双语（越南语/英语）数据训练的 v3 Turbo 模型。核心机制：3–8 秒参考音频即时克隆声音（带自动降噪）、25 个内置预设音色、48 kHz 输出、流式合成（CPU 与 GPU 两条推理路径，CPU 走 ONNX Runtime 且默认不依赖 PyTorch）。提供 Python SDK、Gradio Web UI 与 OpenAI 兼容的流式 API，支持 LoRA 微调；配音、有声书等功能仅在官方闭源 App 中提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3–8 秒参考音频即时声音克隆，自动降噪并支持注册复用
- CPU 经 ONNX Runtime 运行（torch-free），GPU 自动切换 PyTorch 并批量推理
- OpenAI 兼容 /v1/audio/speech 流式 API，可配合 Docker 部署
- 支持 LoRA 微调与实验性情绪标记（[cười] 等内联标签）

## 适用场景

- 把越南语文本合成为语音，用于播客或有声内容制作
- 用自己 3–8 秒录音克隆声音并按名称反复调用
- 以 OpenAI 兼容 API 接入实时语音对话/流式应用
- 在消费级 GPU 上用 LoRA 训练自定义音色

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L14: **VieNeu-TTS** is the next generation of on-device Vietnamese TTS: **10,000+ hours** of bilingual training, **insta
> L117: The `vieneu` SDK **defaults to VieNeu-TTS v3 Turbo (48 kHz)**. The minimal install is **torch-free**: on CPU every
> L163: An **OpenAI-compatible streaming API** (`POST /v1/audio/speech`, `pcm`/`wav`, chunked or SSE — works with the Open

## 星数曲线

```mermaid
xychart-beta
    title "pnnbao97/VieNeu-TTS 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 3105 --> 3818
    line [3164, 3188, 3199, 3223, 3246, 3331, 3386, 3423, 3456, 3479, 3505, 3516, 3532, 3539, 3552, 3600, 3624, 3636, 3646, 3656, 3677, 3695, 3713, 3721, 3738, 3759, 3759]
```

2026-11-08 3,164 → 2026-12-08 3,759（+595）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `bd7939732ce0` · [字段定义](../../DATASET.md)*
