# rishikksh20/voxtral-codec-pytoch

⭐ 19 · Python · 推送 2026-11-04 · [GitHub](https://github.com/rishikksh20/voxtral-codec-pytoch) · 个人维护

**Voxtral TTS 音频编解码器的 PyTorch 实现，供 TTS 训练使用**

将 24 kHz 单声道语音波形转换为离散编码的编解码器 PyTorch 复现：因果卷积-Transformer 自编码器，292 维潜变量拆分为 256 维语义 VQ（8192 码本）与 36 维声学 FSQ（每维 21 级），12.5 Hz 帧率、约 2.14 kbps 码率。训练结合 Whisper ASR 蒸馏、多分辨率 STFT 判别器与多种重建损失；提供 dummy 冒烟训练、单元测试与真实音频训练入口。README 声明部分论文细节为近似实现，非完整最终规模复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义 VQ 与声学 FSQ 组合，约 2.14 kbps 超低码率语音编码
- Whisper 基座的 ASR 语义蒸馏训练支持
- 提供 CPU 冒烟测试脚本与 33 项单元测试
- 支持 .wav/.flac 音频数据集训练命令行入口

## 适用场景

- 为 TTS 模型训练生成离散语音 token
- 研究/复现超低码率神经语音编解码器
- 在自有 24 kHz 语音数据上训练编解码器

## 场景标签

`语音合成` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L3: This repository contains a PyTorch implementation of the Voxtral Codec component used to convert 24 kHz mono speech 
> L8: - A 292-dimensional latent split into 256 semantic and 36 acoustic dimensions
> L44: - Approximate bitrate: $12.5 \times (\log_2 8192 + 36 \times \log_2 21) \approx 2.14$ kbps

## 星数曲线

```mermaid
xychart-beta
    title "rishikksh20/voxtral-codec-pytoch 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1fff282279e1` · [字段定义](../../DATASET.md)*
