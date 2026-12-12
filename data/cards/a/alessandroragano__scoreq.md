# alessandroragano/scoreq

⭐ 125 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/alessandroragano/scoreq) · 个人维护

**面向开发者的语音质量评估模型库**

SCOREQ 是基于预训练编码器（SCOREQ 损失）的语音质量评估框架，提供四个预训练指标：自然/合成语音 × 无参考/带参考模式，输出 MOS 分数或与干净语音的距离。通过 PyPI 分发，默认使用 ONNX Runtime 推理，无需 fairseq；另提供 [pytorch] extra 用于微调。要求 Python 3.10+，输入自动重采样到 16 kHz，支持变长音频，推荐裁剪至 10-15 秒；非匹配参考需干净语音样本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个预训练指标覆盖自然/合成语音、无参考/带参考模式
- 默认 ONNX Runtime 推理，避免 fairseq 重依赖
- 支持 CLI 与 Python API 两种调用方式
- 自动重采样至 16 kHz，接受变长输入

## 适用场景

- 评估编解码器/VoIP/语音增强后的自然语音质量
- 评估 TTS、语音转换等合成语音的生成质量
- 无干净参考音频时的盲质量评估

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L3: SCOREQ (pronounced score-Q) is a framework for speech quality assessment based on pre-training the encoder with the 
> L5: This repo provides four speech quality metrics trained with the SCOREQ framework.
> L35: SCOREQ is hosted on PyPi and uses ONNX Runtime inference by default. This removes the need for heavy dependencies l

## 星数曲线

```mermaid
xychart-beta
    title "alessandroragano/scoreq 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 124 --> 126
    line [125, 125]
```

2026-12-10 125 → 2026-12-12 125（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c621979ac717` · [字段定义](../../DATASET.md)*
