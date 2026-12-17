# mdicio/AutoDeep

⭐ 10 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/mdicio/AutoDeep) · 个人维护

**面向表格数据的 AutoML：调参、基准比较并部署模型**

基于 Python 的 AutoML 工具，在时间预算内对表格数据训练与比较梯度提升树（XGBoost/LightGBM/CatBoost）、TabICLv2 基础模型及多种深度表格网络；默认 auto 模式测量本机性能后挑选模型与试验数。经 Hyperopt TPE 做贝叶斯超参优化，保存每数据集最优模型及预处理并支持 predict 新数据。提供 Web 应用、CLI 与 Python API 三种使用方式，GPU 可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 19 种模型：梯度提升树、TabICLv2 基础模型与多种深度表格架构
- Auto 模式按机器与时间预算自动挑选模型、试验数与时间限制
- Hyperopt TPE 贝叶斯超参优化，按模型与数据规模设定搜索空间
- 保存最优模型含预处理，CLI/Web/Python 三种方式可直接预测新行

## 适用场景

- 在多个表格数据集上基准比较树模型与深度模型
- 给定时限内自动完成超参搜索并选出最优模型
- 训练后对新的客户/业务数据批量生成预测

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L14: AutoDeep is a flexible and easy-to-use API for automating machine learning experiments (AutoML) on tabular datasets
> L27: - **Fits your time budget**: `models: auto` measures your machine and picks the models, trials and time limits that

## 星数曲线

```mermaid
xychart-beta
    title "mdicio/AutoDeep 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-17 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `77a1d20c0a17` · [字段定义](../../DATASET.md)*
