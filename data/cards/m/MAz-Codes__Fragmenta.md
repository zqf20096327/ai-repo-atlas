# MAz-Codes/Fragmenta

⭐ 76 · JavaScript · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/MAz-Codes/Fragmenta) · [官网](https://misaghazimi.com/fragmenta) · 个人维护

**给音乐人的开源文本到音频微调、生成与现场演出桌面应用**

Fragmenta 是面向音乐人的开源桌面应用，覆盖生成式 AI 文本到音频的完整流程：内置 Dataset Workbench 构建带标注数据集（支持 librosa tempo/key 分析与 LAION-CLAP 零样本标注）、在 Stable Audio 3 基础检查点上训练 LoRA/DoRA/BoRA 适配器、文本生成最长 120s/380s 音频、风格迁移与区域重绘编辑，以及 4 通道现场演出模式（Ableton Link 同步、MIDI learn）。初始设置后可完全离线运行，数据留在本机。Apple Silicon 走 MLX 无需账户，Medium 模型需 NVIDIA GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数据集构建→LoRA 训练→生成→现场演出一站式流程，无需编码
- Apple Silicon 上经 MLX 运行 Small/Medium 模型且无需账户
- 批量自动标注：DSP 分析（Basic）与 LAION-CLAP 零样本打标（Rich）
- Performance Mode：4 通道采样器，支持 Ableton Link、量化触发与 MIDI 绑定

## 适用场景

- 用自己的音频数据微调出个人音色的 LoRA 适配器
- 实验音乐/声音艺术创作中按文本提示生成长音频素材
- 现场演出中四通道实时生成与效果链演奏

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L23: **Bend the latent space with your own sound: the complete open-source text-to-audio pipeline for musicians.**
> L25: Fragmenta is an open-source app that brings the complete generative AI text-to-audio pipeline to musicians: intuiti
> L27: Built on Stable Audio 3, Fragmenta is designed for all musicians, and especially for experimental music and sonic a

## 星数曲线

```mermaid
xychart-beta
    title "MAz-Codes/Fragmenta 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-19", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-08"]
    y-axis "stars" 67 --> 76
    line [68, 69, 70, 71, 72, 73, 74, 75, 75]
```

2026-11-08 68 → 2026-12-08 75（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `69efa6068242` · [字段定义](../../DATASET.md)*
