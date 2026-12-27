# t4lhawi/Human-Activity-Recognition

⭐ 4 · Jupyter Notebook · MIT · 推送 2026-12-25 · [GitHub](https://github.com/t4lhawi/Human-Activity-Recognition) · 个人维护

**KNN 识别智能手机传感器六类人体活动的教学项目**

基于 UCI Smartphone HAR 数据集（10,299 条样本、561 维特征）构建的监督分类项目，用 KNN 识别走路、上下楼、坐、站、躺六种活动。流程覆盖探索性分析、StandardScaler 特征缩放、GridSearchCV 配合按志愿者分组的 GroupKFold 防泄漏调参、测试集评估，测试集准确率 0.905。提供四个编号 Jupyter notebook 与三个可复用脚本，训练好的 pipeline 以 Joblib 保存。为大学课程（Python avancé 模块）作业项目，数据集需自行从 UCI 下载。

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

- KNN 分类六个活动类别，测试集准确率 0.905、Macro F1 0.901
- 按志愿者分组的 GroupKFold 交叉验证防止数据泄漏
- GridSearchCV 搜索 44 种超参数组合（最优 K=21、manhattan 距离）
- 提供 notebook 与脚本两种运行路径，模型以 Joblib 持久化

## 适用场景

- 学习监督分类完整流程（缩放、调参、防泄漏评估）
- 复现 UCI HAR 数据集上的 KNN 基线结果
- 分析坐/站与步行类活动之间的混淆模式

## 场景标签

 · 领域:机器学习/传感器信号分类

## 证据(README 行号)

> L20: This project builds a supervised classifier that recognizes six everyday activities from accelerometer and gyroscop
> L79: |6|Hyperparameter optimization|`GridSearchCV` with 5-fold cross-validation **grouped by volunteer** (`GroupKFold`) 

## 星数曲线

```mermaid
xychart-beta
    title "t4lhawi/Human-Activity-Recognition 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-27 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `ac627ce946ad` · [字段定义](../../DATASET.md)*
