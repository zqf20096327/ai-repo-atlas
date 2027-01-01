# golab-ai/Suiren-Property-Prediction

⭐ 13 · Python · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/golab-ai/Suiren-Property-Prediction) · 组织维护 · 中文 README

**对 Suiren 分子预训练模型做微调以预测分子性质**

基于 PyTorch 的微调框架，将 Suiren 预训练分子模型（含学习构象平均特征的 Suiren-ConfAvg 变体）适配到下游性质预测任务，支持回归（密度、溶解度）与分类（ADMET）两类任务。数据以含 SMILES 与 value 两列的 CSV 输入，提供随机划分与预定义划分三种数据组织方式；训练用 torch.distributed 多 GPU 启动，微调后可用 inference.py 对单条 SMILES 或 CSV 批量预测。权重发布在 Hugging Face 与 ModelScope。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持回归与分类两类分子性质预测微调任务
- torch.distributed 多 GPU 训练，训练参数（epochs/batch-size/lr 等）可配置
- inference.py 支持单条 SMILES 交互式预测与 CSV 批量预测
- 预训练权重提供 Hugging Face 与 ModelScope 下载渠道

## 适用场景

- 用自有数据微调分子基础模型预测密度、溶解度等性质
- 小样本条件下做 ADMET 类分类任务
- 对 SMILES 列表批量补全性质预测列

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L10: A PyTorch-based fine-tuning framework for adapting Suiren pre-trained molecular models to various downstream proper
> L24: This project provides tools to fine-tune pre-trained molecular encoders for two types of tasks:
> L25: - **Regression**: Predicting continuous molecular properties (e.g., density, solubility)

## 星数曲线

```mermaid
xychart-beta
    title "golab-ai/Suiren-Property-Prediction 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-02 12 → 2027-01-01 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `eb08707ffcc5` · [字段定义](../../DATASET.md)*
