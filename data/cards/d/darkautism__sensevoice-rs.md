# darkautism/sensevoice-rs

⭐ 43 · Rust · 推送 2026-12-16 · [GitHub](https://github.com/darkautism/sensevoice-rs) · 个人维护 · 中文 README

**纯 Rust 实现的 SenseVoiceSmall 语音识别库，支持 CPU 与瑞芯微 NPU**

用 Rust 实现的 SenseVoiceSmall 语音识别库：提供两条运行路径——基于 Candle 加载官方 model.pt 的纯 Rust ASR 路径（含 FSMN-VAD，模型经 hf-hub 自动下载），以及面向瑞芯微 NPU 的 RKNN 路径（需启用 rknpu feature 并先安装 librknnrt.so）。库可处理音频文件或音频流，输出含语言、情绪、事件标签的识别结果；多线程下 NPU 上下文串行共享，建议每线程单独实例化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 实现，无需外部 ONNX Runtime（ort）依赖
- Candle 路径原生加载官方 model.pt，VAD 采用官方 FSMN-VAD
- RKNN 路径支持瑞芯微 NPU 运行，多线程共享单一 NPU 上下文
- 支持音频文件与音频流两种处理方式，输出含语言/情绪/事件标签

## 适用场景

- 在嵌入式设备（瑞芯微 NPU）上离线运行语音识别
- 在 Rust 项目中集成语音转文字能力
- 处理音频流做实时语音识别

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L5: A Pure Rust speech recognition library, using Candle for the non-RKNN runtime and RKNN for Rockchip NPU runtime.
> L34: This library provides two methods: it can process either an audio file or an audio stream.

## 星数曲线

```mermaid
xychart-beta
    title "darkautism/sensevoice-rs 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-11-27 43 → 2026-12-26 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c53ebef5235d` · [字段定义](../../DATASET.md)*
