# kalininalab/ALPAR

⭐ 13 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kalininalab/ALPAR) · [官网](https://alpar.readthedocs.io) · 个人维护

**给研究者用的抗菌药物耐药性基因组学机器学习自动化流水线**

ALPAR 是一个自动化学习流水线，从基因组文件出发依次完成：生成二元突变与表型表、阈值过滤、构建系统发育树、GWAS 分析、PRPS 评分，并针对给定抗生素训练机器学习分类模型（Random Forest / SVM / Gradient Boosting），附带特征重要性分析与通过 DataSAIL 防信息泄漏的数据划分。每个外部工具（snippy、prokka、bakta、panaroo 等）在各自独立 conda 环境中自动创建并运行，版本固定以保证结果可复现。主环境要求 Python 3.12 或 3.13，需通过 mamba 从 conda 渠道安装。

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

- 从基因组文件到 ML 模型的端到端自动化流水线（automatix 命令）
- 分类与回归（MIC 值）双任务支持，可选 autosklearn 参数优化
- 外部工具独立 conda 环境自动创建，版本固定可复现
- DataSAIL 防信息泄漏的 train/val/test 数据划分

## 适用场景

- 对测序基因组做抗菌药物耐药性预测建模
- 对突变-表型数据做 GWAS 与特征重要性分析
- 构建系统发育树并计算 PRPS 评分排除系统发育混淆因素
- 按 MIC 值训练回归模型

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: Automated Learning Pipeline for Antimicrobial Resistance
> L57: From genomic files, creates binary mutation and phenotype tables, applies thresholds, creates phylogenetic tree, co
> L193: Trains machine learning models with classification algorithms on the data and optimizes.

## 星数曲线

```mermaid
xychart-beta
    title "kalininalab/ALPAR 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ce3cfaa3c9fd` · [字段定义](../../DATASET.md)*
