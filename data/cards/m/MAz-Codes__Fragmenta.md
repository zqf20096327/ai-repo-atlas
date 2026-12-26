# MAz-Codes/Fragmenta

⭐ 79 · JavaScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/MAz-Codes/Fragmenta) · [官网](https://misaghazimi.com/fragmenta) · 个人维护

**给音乐人的桌面端文本到音频扩散模型工作台**

Fragmenta 是面向音乐人的开源桌面应用，覆盖文本到音频生成流程：Dataset Workbench 内完成音频切片与标注（librosa BPM/调性分析、LAION-CLAP 零样本自动打标）、在 Stable Audio 3 基座上训练 LoRA/DoRA 适配器、文本生成最长 120s/380s 音频、风格迁移与区域重绘编辑，以及带 Ableton Link 同步与 MIDI 学习的 4 通道现场演出模式。首次设置后可完全离线运行，数据留在本地。需 Python 3.14，不支持 Intel Mac。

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

- 数据集构建到 LoRA 训练、生成、现场演出的一体化流程，无需编码
- Apple Silicon 上经 MLX 运行 Small/Medium 模型，内存占用较低
- DSP（librosa）或 LAION-CLAP 批量自动标注音频文件
- 4 通道演出采样器：Ableton Link 同步、量化触发、MIDI 学习

## 适用场景

- 用自己的音频数据微调 LoRA 适配器生成定制音色
- 为训练准备带文本标注的音频数据集
- 现场演出中实时生成并触发音频片段
- 对已有音频做风格迁移、区域重绘或延长

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L23: **Bend the latent space with your own sound: the complete open-source text-to-audio pipeline for musicians.**
> L25: Fragmenta is an open-source app by Misagh Azimi that brings the complete generative AI text-to-audio pipeline to mu

## 星数曲线

```mermaid
xychart-beta
    title "MAz-Codes/Fragmenta 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 69 --> 80
    line [70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 79]
```

2026-11-27 70 → 2026-12-26 79（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4ca57ad5bd15` · [字段定义](../../DATASET.md)*
