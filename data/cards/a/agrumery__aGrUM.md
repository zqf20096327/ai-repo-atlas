# agrumery/aGrUM

⭐ 62 · Jupyter Notebook · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/agrumery/aGrUM) · [官网](https://agrum.org) · 组织维护

**给开发者的贝叶斯网络等图模型 C++/Python 库**

aGrUM 是基于图模型（贝叶斯网络、影响图、决策树、GAI 网络、马尔可夫决策过程）开发应用的 C++20 库，提供图模型学习、概率推理与规划决策的基础构件；pyAgrum 是经 SWIG 构建的 Python 封装，附加贝叶斯网络概率分类器（兼容 scikit-learn）、因果分析（do-calculus）、动态贝叶斯网络与可解释性工具。通过 pip/conda 安装预编译包即可使用；构建 C++ 核心需用 ACT 工具配合 CMake 与平台编译器。项目源于巴黎第六大学 LIP6 实验室，贡献者需签署贡献政策。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C++20 实现的图模型学习、概率推理与规划决策库
- pyAgrum 提供兼容 scikit-learn 的贝叶斯网络分类器
- 包含因果网络与 do-calculus 因果分析及可解释性工具
- 多线程算法学习/推理，支持细粒度定制

## 适用场景

- 构建基于贝叶斯网络的概率推理应用
- 做因果推断与 do-calculus 分析
- 训练并解释贝叶斯网络分类器
- 对图模型学习与推理做细粒度定制研究

## 场景标签

 · 领域:机器学习/概率图模型

## 证据(README 行号)

> L11: **aGrUM** is a fast and powerful C++ library for developing applications based on graphical models such as Bayesian
> L16: - Probabilistic inference with graphical models
> L100: **aGrUM** was initially developed to support the research of the Graphical Models and Decision team

## 星数曲线

```mermaid
xychart-beta
    title "agrumery/aGrUM 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-29", "2026-12-07"]
    y-axis "stars" 59 --> 63
    line [60, 61, 62, 62]
```

2026-11-07 60 → 2026-12-07 62（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `99981c6064b5` · [字段定义](../../DATASET.md)*
