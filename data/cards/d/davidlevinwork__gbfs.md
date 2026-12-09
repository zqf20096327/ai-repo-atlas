# davidlevinwork/gbfs

⭐ 11 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/davidlevinwork/gbfs) · [官网](https://davidlevinwork.github.io/gbfs/) · 个人维护

**多分类图过滤式特征选择库：自动选互补特征集，可加成本预算**

提供 GB-AFS 与 GB-BC-FS 两个图过滤式特征选择方法的官方实现，面向多分类数据：前者在不指定特征数的情况下找出具有互补类别区分能力的最小特征集，后者在每特征带成本、总成本受预算约束时执行同样选择。机制上基于 k-medoids 聚类与 Mean Simplified Silhouette，支持 4 种可分性度量（JM/Bhattacharyya/Hellinger/Wasserstein），以 CSV 或 DataFrame 读入数据。需 Python 3.10+，从本仓库源码安装，未发布 PyPI。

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

- GB-AFS 自动确定特征数量，选出类别区分能力互补的最小特征集
- GB-BC-FS 支持逐特征成本与总预算约束的特征选择
- 支持 JM、Bhattacharyya、Hellinger、Wasserstein 四种可分性度量
- 输入支持 CSV 文件与 pandas DataFrame，成本可经 cost row 嵌入数据文件

## 适用场景

- 为多分类任务自动选特征子集而不必预先指定特征数
- 特征采集有成本、需要在预算内挑选特征组合的场景
- 工业多传感器系统中的传感器选型（论文案例）
- 降维与维度约简研究的方法对比与复现

## 场景标签

 · 领域:机器学习/特征选择

## 证据(README 行号)

> L9: Official implementation of two graph-based filter methods for feature selection in multi-class classification:
> L11: - **GB-AFS** (Graph-Based Automatic Feature Selection) finds the smallest set of features with complementary class-
> L12: - **GB-BC-FS** (Graph-Based Feature Selection under Budget Constraint) does the same when every feature has a cost 

## 星数曲线

```mermaid
xychart-beta
    title "davidlevinwork/gbfs 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-09"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-02 11 → 2026-12-09 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `841b2891959f` · [字段定义](../../DATASET.md)*
