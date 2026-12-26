# mlesnoff/Jchemo.jl

⭐ 27 · Julia · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mlesnoff/Jchemo.jl) · 个人维护

**Julia 化学计量学与高维数据机器学习工具箱**

面向化学计量学与机器学习的 Julia 包，围绕偏最小二乘回归/判别（PLSR/PLSDA）及非线性扩展（kNN-LWPLS 等）构建，并扩展至信号预处理、降维、回归与判别等方法。采用 model→fit!→predict 的建模工作流，支持 pipeline 组合变换与预测步骤、网格搜索调参（gridscore/gridcv）、kNN 相关函数多线程加速，绘图依赖 Makie 后端。示例数据集存于配套包 JchemoData，教学脚本在 JchemoDemo。适合做光谱建模与多元分析的研究者。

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

- 提供 PLSR/PLSDA 及局部加权非线性扩展（kNN-LWPLS-R/-DA）
- pipeline 函数 pip 支持链式预处理与预测步骤组合
- gridscore/gridcv 两个网格搜索函数用于模型调参（划分验证/交叉验证）
- 部分函数（如 kNN 选择）支持多线程加速，支持 Float32 计算

## 适用场景

- 对光谱数据做预处理、降维并建立回归或判别模型
- 用交叉验证网格搜索调优预测模型参数
- 在百万级观测的高维数据上做多元 PLSR 建模

## 场景标签

 · 领域:化学计量学/科学计算

## 证据(README 行号)

> L3: ### A Julia tool-box for chemometrics and machine learning
> L12: methods** and their non-linear extensions, in particular locally weighted PLS models (**kNN-LWPLS-R** & **-DA**; e.
> L32: 3) Function `predict` computes the predictions.

## 星数曲线

```mermaid
xychart-beta
    title "mlesnoff/Jchemo.jl 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-27 27 → 2026-12-26 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ebebb1749987` · [字段定义](../../DATASET.md)*
