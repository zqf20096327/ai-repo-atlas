# Aketirani/audio-mnist

⭐ 12 · Python · 推送 2026-12-27 · [GitHub](https://github.com/Aketirani/audio-mnist) · 个人维护

**从音频特征识别说话人性别的机器学习项目**

基于 AudioMNIST 数据集的语音分类实现：从录音中提取统计、音高与谱包络共 52 维声学特征，经特征选择后用 XGBoost 训练性别识别模型，覆盖数据处理、模型调参、训练与预测全流程。采用说话人不相交的数据划分与五折分层组交叉验证，在 3,000 条未见说话人录音上报告 99.03% 准确率。提供 GUI 与命令行两种运行方式，数据管理与 PostgreSQL 集成。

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

- 52 维声学特征提取（时域/频域/音高/谱包络）
- 说话人不相交划分与五折分层组交叉验证
- GUI 与命令行两种运行模式
- 在 3,000 条未见说话人录音上评估并给出混淆矩阵

## 适用场景

- 跑通一个完整的语音声学特征分类流程
- 学习说话人不相交的模型评估方法
- 复现 AudioMNIST 数据集上的 XGBoost 训练实验

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3:  Implementation of a voice classification model using acoustic features extracted from audio recordings and XGBoost.
> L11: This project classifies voice recordings using statistical, pitch and spectral envelope features. The object-orient
> L84: |Model Training|XGBoost with early stopping and validation-based threshold selection|

## 星数曲线

```mermaid
xychart-beta
    title "Aketirani/audio-mnist 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-26 12 → 2026-12-29 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `a7f3647bc8ca` · [字段定义](../../DATASET.md)*
