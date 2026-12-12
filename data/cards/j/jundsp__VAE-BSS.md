# jundsp/VAE-BSS

⭐ 47 · Python · GPL-3.0 · 推送 2026-11-16 · [GitHub](https://github.com/jundsp/VAE-BSS) · 个人维护

**面向图像与音频混合信号的无监督 VAE 盲源分离库**

PyTorch 实现的变分自编码器盲源分离模型，配套训练与评估程序（train.py/evaluate.py），对应论文 EUSIPCO 2021。支持分离 MNIST 手写数字混合图像与两音符混合音频（从频谱图分离），提供约 75 MB 预训练图像模型；音频版本无预训练模型，需在合成音符数据（可自建 44.1 kHz 单声道 wav）上自行训练。训练支持断点续训、超参数配置，评估输出 SI-SDR/SIR/SAR 指标；89 M 参数模型，建议使用 GPU（可用 Apple-silicon MPS）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无监督盲源分离：训练与评估程序不接触真实源图/源音频
- 提供 MNIST 预训练模型（K=2/3/4 源）与 VAE/VAEM/VAEW 多模型对比
- 支持断点续训（保存优化器与随机状态）与可配置超参数
- 评估输出 SI-SDR、SIR、SAR 指标与频谱图

## 适用场景

- 复现论文中 VAE 盲源分离实验结果
- 在自定义音符数据上训练音频分离模型
- 对比 VAE、掩码 VAE 与理想掩码上限的分离质量

## 场景标签

 · 领域:机器学习/信号处理研究

## 证据(README 行号)

> L5: A PyTorch model of the variational auto-encoder for unsupervised blind source separation, with training and evaluati
> L30: **`evaluate.py`** uses models that we pre-trained in an unsupervised way to separate mixed MNIST handwritten digit 
> L48: The audio version separates mixtures of two musical notes from their spectrograms, as in the paper's MUMS experimen

## 星数曲线

```mermaid
xychart-beta
    title "jundsp/VAE-BSS 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-04", "2026-12-12"]
    y-axis "stars" 46 --> 49
    line [48, 47, 47]
```

2026-11-13 48 → 2026-12-12 47（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2c442ffaa40f` · [字段定义](../../DATASET.md)*
