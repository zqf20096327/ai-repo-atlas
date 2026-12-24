# ZhiningLiu1998/self-paced-ensemble

⭐ 262 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ZhiningLiu1998/self-paced-ensemble) · [官网](https://arxiv.org/abs/1909.03500v3) · 个人维护 · 中文 README

**面向科研的类别不平衡分类集成学习框架**

实现 ICDE 2020 论文 Self-paced Ensemble 的 Python 库，用于大规模高度不平衡数据的分类任务。核心机制为每轮迭代执行严格平衡的欠采样，不依赖样本间距离计算，因此可用于含类别特征或缺失值的数据；支持多分类，可适配 C4.5、SVM、GBDT、神经网络等基础学习器。API 与 sklearn.ensemble 分类器风格一致，另附 5 种集成基线实现与 PMML 导出示例（需 Java）。作者声明该项目已并入 imbalanced-ensemble。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮严格平衡欠采样，不依赖样本距离度量
- 支持多分类，兼容 C4.5/SVM/GBDT/神经网络等基础模型
- API 与 sklearn.ensemble 分类器用法一致
- 内置 SMOTEBoost、RUSBoost 等 5 种集成基线实现

## 适用场景

- 处理不平衡比例超过 100:1 的工业级大规模分类数据
- 为含类别特征或缺失值的数据集做不平衡学习
- 在 sklearn 流程中替换分类器以对比不平衡学习方法

## 场景标签

 · 领域:机器学习/不平衡分类

## 证据(README 行号)

> L46: **Self-paced Ensemble (SPE) is an ensemble learning framework for massive highly imbalanced classification. It is a
> L92: SPE performs strictly balanced under-sampling in each iteration and is therefore very *computationally efficient*. 

## 星数曲线

```mermaid
xychart-beta
    title "ZhiningLiu1998/self-paced-ensemble 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-13", "2026-12-24"]
    y-axis "stars" 260 --> 263
    line [261, 262, 262]
```

2026-12-10 261 → 2026-12-24 262（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `53718ac60ac9` · [字段定义](../../DATASET.md)*
