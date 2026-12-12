# Hengyu99/BioDiff-Spectrally-consistent-diffusion-modeling-for-high-fidelity-physiological-signal-generation

⭐ 3 · Python · 推送 2026-12-08 · [GitHub](https://github.com/Hengyu99/BioDiff-Spectrally-consistent-diffusion-modeling-for-high-fidelity-physiological-signal-generation) · [官网](https://www.sciencedirect.com/science/article/abs/pii/S0957417426037280) · 个人维护 · 中文 README

**EEG/ECG 生理信号生成的扩散模型（PyTorch 官方实现）**

论文 BioDiff 的官方 PyTorch 实现，用扩散模型生成单通道 EEG 与 ECG 波形。方法包含 Bio-Decompose（对解码器特征做傅里叶系数门控分解振荡分量与基带趋势）与 Amplitude-Spectrum Loss（时域+FFT 实虚部的振幅谱损失）。面向科研用户：提供 CPU 快速冒烟验证、真实数据训练流程（Epilepsy/MIT-BIH/Sleep-EDF），生成波形附加类别标签用于下游半监督分类；许可部分尚待澄清。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Bio-Decompose 傅里叶系数分解与振幅谱损失（ASL）
- CPU 即可运行冒烟验证流程（venv + requirements.txt）
- 提供 699 MB 训练数据发布包（三个数据集与 AE 权重）
- 生成指标含 Log-PSD MSE、Context-FID、DTW

## 适用场景

- 为 EEG/ECG 分类任务生成增强训练样本
- 在小标注预算下做半监督生理信号分类
- 复现论文的生成质量与消融实验

## 场景标签

 · 领域:科研/深度学习/生理信号

## 证据(README 行号)

> L52: BioDiff generates single-channel EEG and ECG waveforms. Physiological signals concentrate much of their energy at l
> L9: Paper · CPU quick start · Real-data training · 简体中文

## 星数曲线

```mermaid
xychart-beta
    title "Hengyu99/BioDiff-Spectrally-consistent-diffusion-modeling-for-high-fidelity-physiological-signal-generation 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b3fb4bf60287` · [字段定义](../../DATASET.md)*
