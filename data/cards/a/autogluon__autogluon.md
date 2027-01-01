# autogluon/autogluon

⭐ 10,914 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/autogluon/autogluon) · [官网](https://auto.gluon.ai/) · 组织维护

**AutoML 库：表格/时序/多模态数据自动建模预测**

AutoGluon 是自动化机器学习库，对表格、时间序列和多模态数据自动完成模型选择与组合训练，几行代码即可训练模型并生成预测。提供 TabularPredictor、TimeSeriesPredictor、MultiModalPredictor 三类任务接口，基于 Python 3.10-3.13，支持 Linux/macOS/Windows，可通过 pip 或 Conda 安装，另提供云端训练部署途径（AWS Cloud、Docker 容器、SageMaker）。维护方接受社区代码贡献，文档采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3 行代码完成端到端模型训练与预测
- 自动搜索最优模型组合，覆盖传统 ML 到基础模型
- 三类预测器：表格、时间序列、多模态
- 提供云端部署途径与官方 Docker 容器

## 适用场景

- 对表格数据快速训练分类/回归模型
- 做时间序列概率预测
- 处理含文本的表格多模态建模
- 在 SageMaker 上托管运行 AutoML 流程

## 场景标签

 · 领域:机器学习/AutoML

## 证据(README 行号)

> L15: AutoGluon automates machine learning on data such as tables and time series, helping you achieve strong predictive 
> L17: From classic ML algorithms to foundation models, the options keep multiplying — but which one should you use? AutoG
> L37: predictor = TabularPredictor(label="class").fit("train.csv", presets="best")

## 星数曲线

```mermaid
xychart-beta
    title "autogluon/autogluon 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10848 --> 10920
    line [10854, 10856, 10855, 10856, 10857, 10862, 10865, 10866, 10867, 10868, 10864, 10868, 10869, 10870, 10871, 10875, 10879, 10884, 10886, 10888, 10909, 10914]
```

2026-12-02 10,854 → 2027-01-01 10,914（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `5546b8f6d91b` · [字段定义](../../DATASET.md)*
