# gfdb/wav2aug

⭐ 21 · Python · Apache-2.0 · 推送 2026-11-08 · [GitHub](https://github.com/gfdb/wav2aug) · 个人维护

**面向语音任务的通用波形数据增强策略库**

基于 PyTorch 的语音波形增强库，提供一次标定、跨任务复用的增强策略。默认配置为论文中的 top-6 策略池（噪声添加、频率/时间丢弃、速度扰动、幅度削波、块交换等），每次调用按有放回方式采样两种增强并顺序施加；可通过 top_k 参数扩展至全部 9 种增强。依赖 TorchCodec 解码音频，首次初始化会从 Hugging Face 下载约 569 MB 噪声档案并预载入内存，也可指定本地噪声目录替代下载。支持设置随机种子保证可复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 9 种波形增强算子，默认 top-6 策略池
- 单一种子控制全部随机操作（PyTorch RNG）
- 可指定本地噪声目录替代 Hugging Face 下载
- noise_dtype 支持 FP16 以减半噪声库内存占用

## 适用场景

- 为 ASR 训练数据生成增强波形
- 为关键词检测、情感识别等语音任务扩充训练数据
- 在无网络环境下使用本地噪声库做数据增强

## 场景标签

 · 领域:语音/机器学习工具

## 证据(README 行号)

> L3: Wav2Aug is a PyTorch waveform augmentation policy with settings calibrated once
> L72: The default top-6 pool contains noise addition, frequency dropout, time dropout,
> L94: **Randomness**: all stochastic ops use PyTorch RNGs. Set a single seed and be done, e.g. `torch.manual_seed(0)`, `t

## 星数曲线

```mermaid
xychart-beta
    title "gfdb/wav2aug 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-22 21 → 2026-12-21 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ef32ffaa329c` · [字段定义](../../DATASET.md)*
