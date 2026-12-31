# ssinder/ampml

⭐ 13 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ssinder/ampml) · 个人维护

**抗菌肽分类的可复现基准：一套评估协议与审计管线**

面向抗菌肽（AMP）活性预测任务的可复现机器学习基准工程：提供 2,557 样本 × 4,921 维特征表、六个模型（梯度提升等）的对比结果、独立留出测试集，以及五层共 30 项数值校验的验证审计管线。核心产出是一次命令即可重跑全部数字的管线（run_all.sh）、SHAP 归因，以及对负样本分布偏差的量化分析。附 CLI：predict 可对新特征表打分，benchmark 输出指标，verify 运行审计。作者声明上游序列构建因 MMseqs2 参数未记录而不可复现。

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

- 一条命令复现全部结果，五层审计重算 30 项数值
- 留出测试集（n=384）不参与模型选择，测试集准确率 0.8646
- 量化负样本分布偏差：长度均衡化后准确率下降约 2.8 点
- SHAP 逐模型归因与特征维度精确对账（4921 维零差异）

## 适用场景

- 复现并独立核验一个 AMP 分类的全部已发布数字
- 评估不同负样本构造对肽分类模型指标的影响
- 用 predict 命令对候选肽特征表生成预测标签与概率

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3: **A reproducible, independently audited machine learning benchmark for antimicrobial peptide classification**
> L21: contribution**. It ships a complete, one-command reproduction pipeline, a
> L155: `predict` scores a feature table with the Gradient Boosting model and writes

## 星数曲线

```mermaid
xychart-beta
    title "ssinder/ampml 星数(近 6 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-06", "2026-12-16", "2026-12-25", "2026-12-31"]
    y-axis "stars" 10 --> 55
    line [52, 47, 24, 15, 13, 13]
```

2026-12-01 52 → 2026-12-31 13（-39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `db7fd4d821e6` · [字段定义](../../DATASET.md)*
