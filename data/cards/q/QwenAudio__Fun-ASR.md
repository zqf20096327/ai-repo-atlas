# QwenAudio/Fun-ASR

⭐ 1,628 · C · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/QwenAudio/Fun-ASR) · [官网](https://huggingface.co/spaces/FunAudioLLM/Fun-ASR-Nano) · 组织维护 · 中文 README

**端到端语音识别模型家族：中文方言/31语种转录**

Tongyi Lab 发布的端到端语音识别模型家族：Fun-ASR-Nano 支持中英日及 7 大方言、26 种地区口音，800M 参数，训练数据达数千万小时；Fun-ASR-MLT-Nano 支持 31 种语言。提供四条推理路径：Transformers 原生加载、FunASR 工具包、vLLM 高吞吐批处理/流式/WebSocket 服务、llama.cpp/GGUF 单二进制 CPU 运行。可组合 FSMN-VAD 与 CAM++ 实现说话人分离；模型本身不输出说话人标签，CTC 时间戳在 HF 检查点尚不可用需用 ModelScope 版本。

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

- 四条部署路径：Transformers、FunASR、vLLM、llama.cpp/GGUF（无 GPU/无 Python）
- 中文 7 大方言与 26 种地区口音；MLT 检查点覆盖 31 种语言
- vLLM 批处理较 PyTorch 快 16 倍，提供实时 WebSocket 服务与流式 SDK
- 音乐背景歌词识别与远场高噪声场景优化

## 适用场景

- 会议录音、车载、工业现场等远场高噪声场景转录
- 中文方言与地区口音语音的识别
- 31 种语言的多语种音频转写
- 本地设备离线运行识别服务（GGUF 二进制）

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: Fun-ASR is a family of end-to-end speech recognition models from Tongyi Lab. Checkpoint capabilities are distinct: F
> L83: ### Run on CPU / edge — llama.cpp / GGUF (no GPU, no Python)
> L155: Fun-ASR natively integrates the vLLM engine for high-throughput batch inference and production-grade real-time str

## 星数曲线

```mermaid
xychart-beta
    title "QwenAudio/Fun-ASR 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1604 --> 1630
    line [1606, 1609, 1610, 1612, 1611, 1612, 1613, 1614, 1617, 1616, 1617, 1620, 1622, 1623, 1625, 1626, 1628, 1628]
```

2026-11-12 1,606 → 2026-12-11 1,628（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `13f48700ecb3` · [字段定义](../../DATASET.md)*
