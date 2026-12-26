# pnnbao97/VieNeu-TTS

⭐ 4,015 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/pnnbao97/VieNeu-TTS) · [官网](https://www.vieneu.io) · 个人维护

**越南语 TTS 模型库：离线推理与即时音色克隆**

面向越南语文本转语音的开源项目，训练数据达 10,000+ 小时双语语料。核心能力包括 3–8 秒参考音频的即时音色克隆（带自动去噪）、25 个内置预设音色（覆盖北部/中部/南部三类口音）、48kHz 音频输出、流式推理（GPU 首音频约 115ms）与批量生成。CPU 路径基于 ONNX Runtime（无需 PyTorch），GPU 路径自动切换 PyTorch 并支持 CUDA graph 与连续批处理。提供 Python SDK、Gradio Web UI、OpenAI 兼容 API 与 Docker 部署，支持 LoRA 微调；配音、讲座、有声书等高级功能仅在官方 VieNeu App 提供。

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

- 即时音色克隆：3–8 秒参考音频，自动参考去噪
- CPU 上 ONNX Runtime torch-free 推理，GPU 自动切换 PyTorch 批处理
- OpenAI 兼容流式 API（/v1/audio/speech），可对接 OpenAI SDK/Pipecat/LiveKit
- LoRA 微调支持在单张消费级 GPU 上训练自定义音色

## 适用场景

- 将越南语文本转换为语音（默认音色或克隆音色）
- 为播客/对话场景批量生成多说话人音频
- 在 CPU 或移动/ARM 设备上部署越南语 TTS（v3 Nano）
- 用 LoRA 微调训练自己的越南语朗读风格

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
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3585 --> 4054
    line [3624, 3636, 3646, 3656, 3677, 3695, 3713, 3721, 3738, 3759, 3765, 3786, 3795, 3802, 3805, 3824, 3842, 3851, 3866, 3881, 3907, 3931, 3944, 3967, 3987, 4004, 4015]
```

2026-11-27 3,624 → 2026-12-26 4,015（+391）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `317a893ae4df` · [字段定义](../../DATASET.md)*
