# will-rice/denoisers

⭐ 44 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/will-rice/denoisers) · [官网](https://huggingface.co/spaces/wrice/denoisers) · 个人维护

**音频波形去噪的 PyTorch 库：推理与训练一站式**

基于 PyTorch/PyTorch Lightning 的音频去噪库，提供 WaveUNet 与 UNet1D 两种网络架构，支持从 Hugging Face Hub 加载预训练模型直接对音频文件去噪，也可用自有数据（wav/flac/mp3/ogg）训练，内置多种损失函数（L1、多分辨率 STFT）与评测指标（PESQ、STOI、DNS-MOS、SNR 系列），并提供 gradio 演示、数据增强、EMA、混合精度训练与模型发布到 Hugging Face Hub 的命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WaveUNet 与 UNet1D 两种架构，覆盖高保真与实时场景
- Hugging Face Hub 提供 6 个预训练模型（含鸟类鸣声去噪）
- CLI 支持 train/publish 命令，可一键推送模型到 Hub
- 内置 PESQ/STOI/DNS-MOS 等音频质量指标与多分辨率 STFT 损失

## 适用场景

- 对语音录音文件做去噪处理
- 用自建干净/噪声音频数据训练自定义去噪模型
- 对野生动物录音（如鸟鸣）做降噪预处理

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L8: Denoisers is a comprehensive deep learning library for audio denoising with a focus on simplicity, flexibility, and 
> L17: - **Pre-trained Models**: Ready-to-use models available on Hugging Face Hub
> L43: …（4 行代码略）

## 星数曲线

```mermaid
xychart-beta
    title "will-rice/denoisers 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-28 44 → 2026-12-27 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `0663ce38f505` · [字段定义](../../DATASET.md)*
