# kirushyk/le

⭐ 26 · C · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kirushyk/le) · 个人维护

**纯 C 编写的底层机器学习库，含 MLP/SVM 等模型**

以可读性和易用为目标的底层机器学习库，纯 C 实现、通过 GObject 采用面向对象方式，提供 C++/Python 语言绑定并计划支持 Rust。已实现多项式回归、SVM、MLP、k-NN 四类模型，支持 BGD、带动量的 SGD、SMO 优化算法，后端支持 CUDA 与 Apple MPS。作者最初作为学习 Andrew Ng 深度学习课程的项目创建，现用于复现论文模型与实验。安装方式为从源码构建，附带 Le Playground 与 Le MNIST Inspect 工具及 C/C++/Python 示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 C + GObject 实现，提供 C++/Python 绑定
- 内置多项式回归、SVM、MLP、k-NN 模型
- 支持 CUDA 与 Apple MPS 两种计算后端
- 附带 Le Playground 与 MNIST Inspect 工具

## 适用场景

- 在 C/C++/Python 程序中调用基础机器学习模型
- 阅读源码学习机器学习算法的底层实现
- 复现论文或开源项目中的模型进行实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: **Le** is a low-level machine learning library designed for readability and ease of use. Written in pure C, it, howe
> L15: At this moment following ML models are implemented:

## 星数曲线

```mermaid
xychart-beta
    title "kirushyk/le 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-11-27 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `62d9d7b8b5be` · [字段定义](../../DATASET.md)*
