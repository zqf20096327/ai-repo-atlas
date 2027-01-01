# QwenAudio/Fun-ASR

⭐ 1,656 · C · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**通义实验室语音识别模型库：本地CPU转写与多路径部署**

来自 Tongyi Lab 的 Fun-ASR 语音识别模型仓库，包含 Fun-ASR-Nano（中英日、7种方言、26种口音、800M 参数）与 31 语言的 MLT-Nano 两个检查点。提供多条使用路径：Transformers 原生加载、FunASR 工具包、llama.cpp/GGUF 纯 CPU 推理（无 Python）、vLLM 高吞吐批处理与流式服务，另有 Windows 离线字幕应用与 Colab 微调（LoRA）。支持 token 级时间戳、VAD 分段、说话人分离（组合 fsmn-vad 与 cam++）、歌词识别；说话人标签非检查点原生能力，长音频在 vLLM 单遍解码下可能截断需预分段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fun-ASR-Nano 支持中英日，含 7 大方言与 26 种地区口音
- MLT-Nano 检查点覆盖 31 种语言，侧重东亚与东南亚语言
- llama.cpp/GGUF 纯 CPU 本地推理，无需 GPU 与 Python
- vLLM 原生集成：离线批处理、流式 SDK 与 WebSocket 服务三种模式

## 适用场景

- 会议或车载等远场高噪声环境下的语音转写
- 视频/录音批量生成 SRT、WebVTT 字幕文件
- 边缘设备或纯 CPU 环境离线运行语音识别
- 31 种多语言语音的批量转写与实时字幕服务

## 场景标签

`语音识别` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of speech recognition models from Tongyi Lab. Use **Nano** for Chinese (including Cantonese), En
> L66: # Native Transformers quickstart
> L217: Fun-ASR natively integrates the vLLM engine for high-throughput batch inference and production-grade real-time str

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1614 --> 1659
    line [1617, 1620, 1622, 1623, 1625, 1626, 1628, 1631, 1630, 1632, 1634, 1635, 1636, 1639, 1640, 1641, 1642, 1643, 1644, 1647, 1648, 1655, 1656]
```

2026-12-02 1,617 → 2027-01-01 1,656（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `8b0adcca7e1a` · [字段定义](../../DATASET.md)*
