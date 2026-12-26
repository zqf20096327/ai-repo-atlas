# aquemy/HCBR

⭐ 11 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/aquemy/HCBR) · 个人维护

**面向非结构化特征空间的超图案例推理二分类库**

基于超图案例推理的二分类器实现：训练案例即特征上的超边，超边交集划分特征空间，类别支持度由划分元素的凸组合给出。提供 C++ 实现、Python scikit-learn 估计器（兼容 pipeline/交叉验证/序列化）及 hcbr 命令行工具（fit/predict/evaluate/explain/info）。依赖 CMake 3.25 与 C++23 编译器构建；无 predict_proba，训练不保证收敛。面向研究者使用，附两篇已发表论文与默认超参数的实验协议。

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

- scikit-learn 估计器接口，支持 pipeline、交叉验证与 pickle 序列化
- explain 输出每个划分元素的贡献、类别案例计数与近邻案例
- 自包含跨平台模型文件，相同输入写出相同字节
- 附 44,800 次拟合的默认值实验，协议与原始数据随仓库公开

## 适用场景

- 对取值为类别的非结构化特征做二分类
- 需要给出预测构成解释的分类任务
- 复现论文中的超图案例推理实验

## 场景标签

 · 领域:机器学习/分类算法

## 证据(README 行号)

> L3: A binary classifier for unstructured feature spaces. Each training case is a hyperedge over the
> L35: `HCBRClassifier` is a scikit-learn estimator: it works with pipelines, cross-validation and
> L42: >>> model = HCBRClassifier(random_state=0).fit(X, y)

## 星数曲线

```mermaid
xychart-beta
    title "aquemy/HCBR 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-25 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8e9eec9ab22a` · [字段定义](../../DATASET.md)*
