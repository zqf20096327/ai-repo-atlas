# QwenAudio/Fun-ASR

⭐ 1,631 · C · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**通义实验室端到端语音识别模型库，含多语言与方言转写**

Tongyi Lab 的端到端语音识别模型家族，含两个 800M 检查点：Fun-ASR-Nano 支持中英日及 7 种汉语方言、26 种地域口音；Fun-ASR-MLT-Nano 支持 31 种语言。提供四条推理路径：原生 Hugging Face Transformers 快速启动、FunASR 工具包、vLLM 高吞吐批处理与实时 WebSocket 流式服务、llama.cpp/GGUF 单二进制 CPU 运行。支持说话人分离（经 FSMN-VAD + CAM++ 组合管线）、歌词识别、微调；检查点本身不输出说话人标签，部分功能依赖组合模型。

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

- Fun-ASR-MLT-Nano 支持 31 种语言，Nano 支持中文 7 方言 26 地域口音
- 四条部署路径：Transformers / FunASR / vLLM / llama.cpp GGUF
- vLLM 路径提供离线批处理、流式 SDK 与实时 WebSocket 三种模式
- llama.cpp/GGUF 单二进制运行，内置 FSMN-VAD，无需 Python

## 适用场景

- 会议录音、车载与工业场景的远场高噪声语音转写
- 中文方言与地域口音语音的识别
- 长音频批量转写与实时字幕流式服务
- 边缘设备/CPU 上以单二进制运行语音识别

## 场景标签

`语音识别` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of end-to-end speech recognition models from Tongyi Lab. Checkpoint capabilities are distinct: F
> L24: |Fun-ASR-Nano (⭐ HF / Transformers · HF / FunASR)|Speech recognition supports Chinese, English, and Japanese. Chine
> L34: Transcribe with the released Transformers 5.17.0 package. No toolkit installation or remote Python code is needed. 

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 18 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1604 --> 1633
    line [1606, 1609, 1610, 1612, 1611, 1612, 1613, 1614, 1617, 1616, 1617, 1620, 1622, 1623, 1625, 1626, 1628, 1631]
```

2026-11-13 1,606 → 2026-12-12 1,631（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `28bb919bccea` · [字段定义](../../DATASET.md)*
