# gyrdym/ml_algo

⭐ 197 · Dart · BSD-2-Clause · 推送 2026-12-04 · [GitHub](https://github.com/gyrdym/ml_algo) · [官网](https://gyrdym.github.io/ml_algo/) · 个人维护

**为 Dart 开发者提供原生机器学习算法的库**

面向 Dart/Flutter 开发者的机器学习算法库，覆盖分类（逻辑回归 SGD/BGD/Newton、Softmax 回归、决策树、KNN）、回归（Lasso、多种梯度下降线性回归、KNN 回归）、聚类与检索（KDTree、局部敏感哈希），并内置交叉验证做超参数选择。目标是 Dart VM 与 Flutter，核心功能可在 Web 应用中经 WebAssembly 使用。模型可序列化为 JSON 并从文件读回做预测。依赖同生态的 ml_preprocessing、ml_dataframe、ml_linalg 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分类/回归/检索算法的 Dart 原生实现，含 L2/Lasso 正则化变体
- CrossValidator 交叉验证用于超参数选择与模型评估
- 模型支持保存为 JSON 文件并读回进行预测
- 支持 Dart VM、Flutter，核心功能可经 WebAssembly 用于 Web

## 适用场景

- 在 Flutter 移动应用中训练分类或回归模型
- 用 Dart 做数据科学实验与模型交叉验证
- 在本地保存训练好的模型并加载后做批量预测

## 场景标签

 · 领域:机器学习/通用算法库

## 证据(README 行号)

> L19: The main purpose of the library is to give native Dart implementation of machine learning algorithms to those who a
> L20: interested both in Dart language and data science. This library aims at Dart VM and Flutter. It is also possible to
> L32:  - LogisticRegressor.

## 星数曲线

```mermaid
xychart-beta
    title "gyrdym/ml_algo 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-12-09", "2026-12-10"]
    y-axis "stars" 196 --> 199
    line [198, 197, 197]
```

2026-11-11 198 → 2026-12-10 197（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `92628d0e02ee` · [字段定义](../../DATASET.md)*
