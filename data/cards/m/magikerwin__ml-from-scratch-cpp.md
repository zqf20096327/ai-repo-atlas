# magikerwin/ml-from-scratch-cpp

⭐ 32 · C++ · MIT · 推送 2026-12-25 · [GitHub](https://github.com/magikerwin/ml-from-scratch-cpp) · [官网](https://magikerwin.github.io/ml-from-scratch-cpp/) · 个人维护

**C++17 从零实现的机器学习/深度学习算法 header-only 库**

用纯 C++17 标准库从零实现经典机器学习与深度学习算法：线性/逻辑回归、k-NN、k-Means、决策树、随机森林、MLP、2D CNN、协同过滤、PCA，以及 SGD/RMSProp/Adam/AdamW 优化器，零第三方依赖，以 header-only 头文件提供统一的 fit/predict API。面向学习算法原理或需要无依赖 C++ 实现的开发者。含 18 个 CTest 测试套件、ASan/UBSan 验证、与 NumPy/Python 的基准对比，并通过 Emscripten 编译为 WebAssembly 提供浏览器交互演示。WebAssembly 本地构建需安装 Emscripten。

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

- 13 种算法的 header-only C++17 实现，零第三方依赖
- 统一 fit/predict API 与共享 ml/ 核心库（矩阵、CSV、指标、预处理、优化器）
- Emscripten 编译的 WebAssembly Studio 浏览器演示
- 与 NumPy/Python 的 7 项工作负载基准对比

## 适用场景

- 从源码学习机器学习算法的实现细节
- 在 C++ 项目中以无依赖方式调用基础 ML 算法
- 在浏览器交互观察决策边界、优化器轨迹与 CNN 训练

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: > Header-only C++17 implementations of classic machine learning and deep learning algorithms with **zero third-party
> L13: - **Zero external dependencies:** Pure standard library C++17 (`namespace ml`), no Eigen/OpenCV/Python required to 

## 星数曲线

```mermaid
xychart-beta
    title "magikerwin/ml-from-scratch-cpp 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-29"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-12-26 32 → 2026-12-29 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `2ad74509ab41` · [字段定义](../../DATASET.md)*
