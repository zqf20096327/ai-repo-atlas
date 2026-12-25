# MehmoodCoder/Customer_Churn_Prediction_ML_System

⭐ 12 · Jupyter Notebook · 推送 2026-10-18 · [GitHub](https://github.com/MehmoodCoder/Customer_Churn_Prediction_ML_System) · 个人维护

**端到端客户流失预测 ML 管线：训练模型并经 FastAPI 提供预测服务**

面向客户留存分析场景的机器学习分类项目：读取客户人口统计、账户时长、使用模式与客服历史数据，训练模型预测流失风险并输出风险分层，通过 FastAPI + Uvicorn 提供推理服务，可用 Swagger UI 测试。训练流程在 Jupyter Notebook 中执行并生成 .joblib 模型文件；完整训练数据来自 Kaggle（约 44 万条，仓库内置代表性样本），需自行下载全量数据。MIT 许可，个人维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端 ML 分类管线：训练、风险分层到 API 推理服务
- FastAPI + Uvicorn 本地服务，Swagger UI 测试预测
- 生成 .joblib 模型文件供服务加载
- 附带客户流失训练数据集及 Kaggle 数据来源说明

## 适用场景

- 按客户特征预测流失风险并划分风险层级
- 学习如何在 Jupyter 中训练模型并通过 FastAPI 部署推理
- 基于 Kaggle 流失数据集做分类建模练习

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L5: The primary objective of this project is to architect an end-to-end Machine Learning classification pipeline that ev
> L24: 1. **Run Machine Learning Pipeline:** Open `Main/main.ipynb` in Jupyter Notebook and execute cells to train models 
> L25: 2. **Run FastAPI Server:** Navigate to the `Main` folder and start the local server using Uvicorn:

## 星数曲线

```mermaid
xychart-beta
    title "MehmoodCoder/Customer_Churn_Prediction_ML_System 星数(近 5 点)"
    x-axis ["2026-10-23", "2026-12-04", "2026-12-14", "2026-12-24", "2026-12-25"]
    y-axis "stars" 7 --> 13
    line [8, 10, 11, 12, 12]
```

2026-10-23 8 → 2026-12-25 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `cc68da3b96ce` · [字段定义](../../DATASET.md)*
