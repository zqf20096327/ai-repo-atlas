# JensBender/hate-speech-detection

⭐ 17 · PureBasic · MIT · 推送 2026-12-11 · [GitHub](https://github.com/JensBender/hate-speech-detection) · 个人维护

**检测社交媒体评论仇恨言论的 BERT 微调项目**

在 ETHOS 仇恨言论数据集（998 条 YouTube/Reddit 评论）上比较 SimpleRNN、LSTM 与微调 BERT（TensorFlow Hub 的 small_bert L-4_H-512_A-8）三种模型的文本分类项目，微调 BERT 测试准确率 78.0%。模型训练、评估指标（准确率/分类报告/混淆矩阵）、架构与超参数均在 README 中完整记录；微调后的 BERT 被集成进 Flask Web 应用与本地 API 端点，用于文本输入并返回是否含仇恨言论的预测。安装部分仅列出所需 Python 包，未提供统一安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微调 Small BERT（TensorFlow Hub）在 Ethos 数据集测试准确率 78.0%
- 完整记录三个模型的架构、超参数与分类报告/混淆矩阵
- Flask Web 应用与 API 端点部署，可本地运行

## 适用场景

- 对社交媒体评论文本进行仇恨言论预测
- 学习 BERT 与 RNN/LSTM 在文本分类上的实现与对比
- 通过 API 端点集成文本审核预测能力

## 场景标签

`微调` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: Implemented a hate speech detector for social media comments using deep learning. The fine-tuned BERT model achieved
> L117: I integrated the fine-tuned BERT model into a Flask web application and an API endpoint, both run locally.

## 星数曲线

```mermaid
xychart-beta
    title "JensBender/hate-speech-detection 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-01 17 → 2026-12-31 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e9ac73adfcf7` · [字段定义](../../DATASET.md)*
