# nextflow-io/hyperopt

⭐ 25 · Nextflow · MPL-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/nextflow-io/hyperopt) · 组织维护

**机器学习模型超参数优化的 Nextflow 流水线**

基于 Nextflow 的概念验证流水线，执行机器学习模型的超参数优化：从 OpenML 或用户提供的数据集准备训练/测试划分，可视化数据，训练多种模型类型，按评估分数报告每个数据集的最优模型。运行环境要求 Unix 系统、Java ≥17 和 Conda 或 Docker，支持本地、HPC 集群或云环境执行。各模块通过 environment.yml 定义 Python 依赖，参数可在 nextflow.config 中配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六步流水线：数据划分→可视化→训练→评估→报告最优模型
- 默认从 OpenML 下载数据集，也支持用户自备数据与划分
- 支持 dummy/gb/lr/mlp/rf 等多种模型类型评估
- 通过 Nextflow Executors 在本地、HPC 或云端执行

## 适用场景

- 对多个数据集批量做模型超参数调优
- 在 HPC 或云端批量训练并筛选最优模型
- 用流水线方式组织训练-评估-报告流程

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3: A proof-of-concept pipeline for performing hyperparameter optimization of machine learning models with Nextflow.
> L41: 4. Train a variety of models on each training set
> L48: * Evaluate against a number of model types (default is `dummy,gb,lr,mlp,rf`)

## 星数曲线

```mermaid
xychart-beta
    title "nextflow-io/hyperopt 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-20 25 → 2026-12-19 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `61b4c6b25a5e` · [字段定义](../../DATASET.md)*
