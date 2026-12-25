# QwenAudio/Fun-ASR

⭐ 1,643 · C · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**面向开发者的端到端语音识别模型族，支持方言与31语言转录**

通义实验室发布的端到端语音识别模型族，含 Fun-ASR-Nano（800M，中英日及7种方言、26种口音）与 Fun-ASR-MLT-Nano（800M，31种语言）两个检查点。提供多条部署路径：原生 Hugging Face Transformers 推理、FunASR 工具包推理与服务、vLLM 批量/流式推理及 WebSocket 服务、llama.cpp/GGUF 离线 CPU 运行。支持 token 级时间戳、歌词识别；说话人分离需组合 FSMN-VAD 与 CAM++ 模型，检查点本身不输出说话人标签。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fun-ASR-MLT-Nano 覆盖 31 种语言的转录
- 支持 7 种中文方言与 26 种区域口音识别
- 原生 token 时间戳，可输出 SRT/WebVTT/JSON 字幕
- vLLM 批量推理与实时 WebSocket 流式服务路径

## 适用场景

- 把会议或车载录音转成带时间戳的字幕文件
- 为多语言音频批量生成转录文本
- 在 CPU/边缘设备上离线运行语音识别
- 对含音乐背景的歌曲做歌词识别

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of end-to-end speech recognition models from Tongyi Lab. Checkpoint capabilities are distinct: F
> L60: **Fun-ASR** focuses on high-precision speech recognition, checkpoint-specific multilingual support, and industry cu
> L113: Transcribe a six-second sample on Linux x86-64 with Fun-ASR-Nano. The first run downloads and verifies the CPU exe

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1614 --> 1645
    line [1617, 1616, 1617, 1620, 1622, 1623, 1625, 1626, 1628, 1631, 1630, 1632, 1634, 1635, 1636, 1639, 1640, 1641, 1642, 1643, 1643]
```

2026-11-26 1,617 → 2026-12-25 1,643（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f2df3c967428` · [字段定义](../../DATASET.md)*
