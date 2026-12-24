# magikerwin/ML-From-Scratch-With-CPP

⭐ 32 · C++ · MIT · 推送 2026-12-24 · [GitHub](https://github.com/magikerwin/ML-From-Scratch-With-CPP) · 个人维护

**给 C++ 工程师与学习者的从零实现经典 ML/DL 算法参考库**

Header-only 的 C++17 库，无第三方依赖，在 `namespace ml` 下从零实现线性回归、逻辑回归、感知机、k-NN、k-Means、CART 决策树、随机森林、MLP、2D CNN、协同过滤等算法，并附共享核心库（矩阵运算、优化器、预处理、评估指标、CSV 读取）。通过 CMake + CTest 提供 16 个测试套件，附 Makefile 运行各算法 demo，可视化图表由脚本导出数据后用 Matplotlib 生成，目标用户为 C++ 工程师与学习者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零外部依赖的 header-only C++17 实现
- 覆盖回归/分类/聚类/集成/神经网络/推荐等 11 类算法
- 统一 fit/predict API 与共享核心库（Matrix、优化器、指标、CSV）
- 16 个 CTest 测试套件并通过 GCC/Clang 严格告警与 ASan/UBSan 验证

## 适用场景

- 作为 C++ 工程师阅读学习经典 ML 算法原理与实现的参考
- 在纯 C++ 环境下运行各算法 demo 观察决策边界与训练曲线
- 复用其 Matrix、优化器、指标等基础组件构建自己的实验代码

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: Header-only C++17 implementations of classic machine learning and deep learning algorithms with **zero third-party d
> L43: ### Build & Run All Tests (CMake + CTest)


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `6f51be72d7b7` · [字段定义](../../DATASET.md)*
