# wq2012/SpeakerRecognitionFromScratch

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/wq2012/SpeakerRecognitionFromScratch) · 个人维护 · 中文 README

**面向课程学员的声纹识别从零实现参考代码**

Udemy、机器之心、深蓝学院、语音之家等平台说话人识别课程的期末项目参考代码：以 PyTorch 和 librosa 为基础，在 LibriSpeech 上训练 LSTM 或 Transformer 说话人编码器，用三元组损失与 EER 指标评估。定位为帮助学习者理解基础概念的最小可运行系统，代码为可读性而简化，未追求性能或工程规范。提供训练、单元测试、评估脚本与多个预训练模型。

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

- 支持 LSTM 与 Transformer 两种网络结构的说话人编码器训练
- 在 LibriSpeech 上以 EER 指标完成端到端评估
- 提供含 SpecAugment 变体的多个预训练模型文件
- 代码按模块划分（数据解析、特征提取、网络、评估）并带单元测试

## 适用场景

- 作为说话人识别课程作业的参考模板或起点
- 从零理解声纹识别的数据、特征、训练与评估全流程
- 在参考系统上实现替代算法作为课程挑战

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: This is the reference code for the final project of the Speaker Recognition course on Udemy, 机器之心, 深蓝学院 and 语音之家.
> L9: In this project, we will build an LSTM-based or Transformer-based speaker recognition system from scratch.
> L11: We will train the neural network on LibriSpeech, and evaluate the Equal Error Rate (EER).

## 星数曲线

```mermaid
xychart-beta
    title "wq2012/SpeakerRecognitionFromScratch 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2027-01-01 48 → 2027-01-02 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a49da78fa92e` · [字段定义](../../DATASET.md)*
