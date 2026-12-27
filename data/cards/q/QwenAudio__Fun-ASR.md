# QwenAudio/Fun-ASR

⭐ 1,647 · C · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**面向开发者的高精度语音识别模型及多路径部署工具**

来自通义实验室的语音识别模型家族：Fun-ASR-Nano 支持中（含粤语及 7 大方言、26 种口音）、英、日语，MLT-Nano 覆盖 31 种语言，各 800M 参数。提供多条推理路径：FunASR 工具包（含说话人分离组合管线、token 时间戳）、原生 Hugging Face Transformers 快速上手、vLLM 高吞吐批处理与 WebSocket 流式服务、llama.cpp/GGUF 纯 CPU 包。另有远场高噪识别与音乐背景歌词识别能力；说话人标签需外接 fsmn-vad/cam++ 模型组合。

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

- Fun-ASR-Nano 支持中文 7 大方言与 26 种区域口音，MLT-Nano 支持 31 种语言
- 多条部署路径：FunASR、原生 Transformers、vLLM 批处理/流式/WebSocket、llama.cpp GGUF CPU 推理
- 原生 token 时间戳，可导出 SRT/WebVTT/JSON 字幕
- vLLM 离线批处理较基线提速 3-5 倍

## 适用场景

- 把录音/视频转成带时间戳的字幕文件
- 会议、车载、工业现场等远场高噪环境语音转写
- 大规模音频的离线批量转写与实时字幕流式服务

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of speech recognition models from Tongyi Lab. Use **Nano** for Chinese (including Cantonese), En
> L52: |Fun-ASR-Nano (⭐ HF / Transformers · HF / FunASR)|Speech recognition supports Chinese, English, and Japanese. Chine
> L81: - **Far-field High-noise Recognition:** Deeply optimized for far-distance sound pickup and high-noise scenarios (su

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 22 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1613 --> 1650
    line [1617, 1616, 1617, 1620, 1622, 1623, 1625, 1626, 1628, 1631, 1630, 1632, 1634, 1635, 1636, 1639, 1640, 1641, 1642, 1643, 1644, 1647]
```

2026-11-28 1,617 → 2026-12-27 1,647（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `36526778c7ee` · [字段定义](../../DATASET.md)*
