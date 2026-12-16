# jman4162/Baseball-Pitch-Sequence-Prediction

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-06-24 · [GitHub](https://github.com/jman4162/Baseball-Pitch-Sequence-Prediction) · [官网](https://jman4162.github.io/Baseball-Pitch-Sequence-Prediction/) · 个人维护

**为棒球分析者提供投球序列预测的多模型 Python 工具包**

Python 包，生成带投手原型、疲劳建模、比赛情境的合成投球数据（每次约 38.4 万行），并用 7 种模型（逻辑回归、随机森林、HMM、AutoGluon、LSTM、1D-CNN、Transformer）预测下一球类型。所有模型共享 fit/predict/predict_proba 接口，提供 k-fold 交叉验证、bootstrap 置信区间、成对统计检验、消融研究与 MLflow 实验跟踪；配置由 YAML 驱动，提供 CLI 命令与 Google Colab 教程笔记本。数据为合成生成，README 未提及真实比赛数据接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 种模型统一 fit/predict/predict_proba 接口，k-fold 基准测试与成对统计检验
- 合成数据生成器：投手原型、8 种序列策略、疲劳建模与比赛情境
- 消融研究（特征重要性、架构变体、数据规模、超参敏感性）与 MLflow 全量实验跟踪
- CLI 命令 pitch-generate/train/benchmark/ablation 与 Colab 交互教程

## 适用场景

- 训练并对比多种序列模型来预测下一颗投球的球种
- 生成带疲劳与比赛情境的合成投球数据集做实验
- 用 MLflow 集中管理棒球预测实验的参数与指标

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L13: A professional-grade Python package for baseball pitch sequence prediction using 7 ML models, with benchmarking, ab
> L17: This project generates synthetic baseball pitch data with realistic pitcher archetypes, pitch sequence strategies, 
> L31: All models share a unified interface (`fit`, `predict`, `predict_proba`) and are benchmarked via k-fold cross-valid


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `331ead5a9262` · [字段定义](../../DATASET.md)*
