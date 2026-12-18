# youssbm/hammerlane

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/youssbm/hammerlane) · 个人维护

**用公开 FMCSA 数据对比表格基础模型与经典 ML 的卡车承运商事故预测基准**

开源基准项目：基于 2020 年 9 月 FMCA 普查、路检与事故档案构建 68 特征、34,212 家承运商的数据集，预测未来 12 个月是否发生联邦可记录事故。核心机制是比较 LimiX-2 表格基础模型与 XGBoost、LightGBM、逻辑回归在同一测试集上的 AUC/PR-AUC，并设计 fleet-size 内对比以排除规模因素，附带一年后时间外推测试。数据随仓库分发，提供 CLI 复现基准与消融实验。限制包括无理赔数据、得分未校准，作者明确不可用于真实承保决策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34,212 家承运商、68 特征的完整基准数据表随仓库分发，无需下载
- LimiX-2 与 XGBoost/LightGBM/逻辑回归的同测试集成对对比与 95% bootstrap 区间
- fleet-size 内 AUC 设计用于控制车队规模的贡献
- 支持时间外推测试、特征消融与全量承运商运行选项

## 适用场景

- 复现或扩展卡车承运商事故风险的表格模型基准
- 评估表格基础模型在小样本（5,000 行）场景下相对经典 ML 的表现
- 学习公开交通安检数据构建预测标签与特征工程的方法
- 作为表格模型评测方法学（splits/bootstrap/时间外推）的参考实现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: **Which trucking carriers will crash next year?** Hammerlane is an open benchmark. It compares a
> L167: python -m hammerlane benchmark --models size_only logistic lightgbm xgboost --out runs/first
> L226: |Methodology|Models, splits, metrics, uncertainty, limits|

## 星数曲线

```mermaid
xychart-beta
    title "youssbm/hammerlane 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fad139df4025` · [字段定义](../../DATASET.md)*
