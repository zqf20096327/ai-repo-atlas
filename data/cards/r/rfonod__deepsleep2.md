# rfonod/deepsleep2

⭐ 22 · Jupyter Notebook · MIT · 推送 2026-12-12 · [GitHub](https://github.com/rfonod/deepsleep2) · [官网](https://doi.org/10.3390/ai3010010) · 个人维护

**面向睡眠研究的轻量 CNN：从整夜 PSG 记录分割睡眠觉醒**

DeepSleep 2.0 是一个 740,551 参数的 1D U-Net 式全卷积网络，以 5 毫秒分辨率从整夜多导睡眠图（PSG）记录中分割非呼吸暂停型睡眠觉醒。通过 Jupyter notebook 提供评估与训练两条路径：评估模式可在无数据集、无 GPU 下复现结果表；训练需约 135 GB 的 PhysioNet/CinC 2018 数据集，推荐 CUDA GPU。提供四个预训练配置（托管于 Hugging Face），用官方 AUPRC/AUROC 打分器评估，支持自定义超参数配置。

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

- 740,551 参数的 5 级编码器/解码器 1D U-Net，整段信号单次前向逐样本输出
- 无数据集、无 GPU 即可复现测试结果（预训练模型分数已缓存）
- 掩码 BCE 损失与信号空间增强（缩放、通道洗牌、高斯注入）
- 官方 PhysioNet score2018.py 打分，以 AUPRC 为主指标

## 适用场景

- 复现 PhysioNet/CinC 2018 睡眠觉醒分割的论文结果
- 在标注 PSG 数据上训练/微调自己的觉醒检测模型
- 对整夜 13 通道生理信号做逐样本觉醒概率预测

## 场景标签

`微调` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: **DeepSleep 2.0** is a compact, U-Net-inspired **1D fully convolutional network** that segments non-apnea **sleep ar
> L16: Sleep arousals are brief intrusions of wakefulness that fragment sleep. Detecting them from PSG is laborious to do 

## 星数曲线

```mermaid
xychart-beta
    title "rfonod/deepsleep2 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-25 22 → 2026-12-24 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `6d6649cc5f24` · [字段定义](../../DATASET.md)*
