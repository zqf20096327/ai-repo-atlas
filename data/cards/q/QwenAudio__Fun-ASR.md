# QwenAudio/Fun-ASR

⭐ 1,655 · C · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**为开发者提供多语言语音识别模型及多路径部署方案**

来自通义实验室的语音识别模型家族仓库：Fun-ASR-Nano 支持中文（含粤语及 7 大方言、26 种地方口音）、英语、日语，MLT-Nano 支持 31 种语言，参数量 800M。提供多条使用与部署路径：FunASR Python 包、原生 Hugging Face Transformers（5.17.0+）、llama.cpp/GGUF CPU 离线运行（无 GPU、无 Python）、vLLM 高吞吐批量与流式推理、WebSocket 实时服务，以及 Windows 桌面应用与 Colab 微调示例。支持 token 时间戳，说话人分离需组合独立的 fsmn-vad 与 cam++ 模型，检查点本身不输出说话人标签。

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

- 中文方言与地方口音覆盖：7 大方言、26 种区域口音，MLT 版本支持 31 种语言
- 多条部署路径：FunASR、原生 Transformers、llama.cpp/GGUF CPU、vLLM、BentoML/OpenLLM 服务
- CPU 可运行：本地转录无需上传音频，Windows 提供 Python 无依赖的 SRT 导出包
- 原生 token 时间戳输出；音乐背景歌词识别

## 适用场景

- 将会议录音或手机录音转为字幕（SRT/WebVTT）
- 本地离线转录中文方言与地方口音语音
- vLLM 批量处理大规模转录与实时字幕流式服务
- 在 Colab CPU 上微调 LoRA 适配特定场景

## 场景标签

`语音识别` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of speech recognition models from Tongyi Lab. Use **Nano** for Chinese (including Cantonese), En
> L58: |Fun-ASR-Nano (⭐ HF / Transformers · HF / FunASR)|Speech recognition supports Chinese, English, and Japanese. Chine
> L64: - **Production deployment** covers realtime WebSocket serving, native vLLM batch/streaming paths, and verified llam

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 23 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 1613 --> 1658
    line [1616, 1617, 1620, 1622, 1623, 1625, 1626, 1628, 1631, 1630, 1632, 1634, 1635, 1636, 1639, 1640, 1641, 1642, 1643, 1644, 1647, 1648, 1655]
```

2026-12-01 1,616 → 2026-12-31 1,655（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3ceaa944a81f` · [字段定义](../../DATASET.md)*
