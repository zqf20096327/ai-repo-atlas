# muhittincamdali/SwiftAI

⭐ 10 · Swift · MIT · 推送 2026-10-29 · [GitHub](https://github.com/muhittincamdali/SwiftAI) · [官网](https://muhittincamdali.github.io/SwiftAI/documentation/swiftai/) · 个人维护

**给 Swift 应用开发者：在设备端纯 Swift 训练运行经典 ML 模型**

SwiftAI 是一个零依赖的 Swift 包，面向 Apple 平台上的应用开发者，提供经典机器学习能力：线性/岭回归、逻辑回归、kNN、朴素贝叶斯、决策树、随机森林、神经网络分类器/回归器、k-means 与 PCA。用户从 CSV 或数组加载数据、切分数据集、一次函数调用训练、评估并以 JSON 保存模型供应用加载。模型经 scikit-learn 同目标函数校验，随机步骤接受 seed 保证跨平台可复现；解码时校验模型文件结构以防损坏文件导致崩溃。要求 Swift 6.2+/Xcode 26+，iOS 15+/macOS 12+ 等平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种监督模型：回归、分类、聚类与 PCA，纯 Swift 零依赖实现
- 与 scikit-learn 1.9.1 相同目标函数与默认值，测试比对系数与概率
- 随机步骤统一接受 seed，跨平台可复现
- 模型/缩放器/管道为 Codable，解码时校验形状与结构

## 适用场景

- 在 iOS/macOS 应用内直接训练并运行分类或回归模型
- 无 Python 工具链的环境下做设备端机器学习
- 从 CSV 数据做聚类或 PCA 降维分析
- 将训练好的模型以 JSON 打包随应用分发加载

## 场景标签

 · 领域:机器学习库

## 证据(README 行号)

> L15: SwiftAI is a Swift package for classical machine learning on Apple platforms: classification,
> L17: developers who want to train or run a model on device, in Swift, without a Python toolchain or a

## 星数曲线

```mermaid
xychart-beta
    title "muhittincamdali/SwiftAI 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cb801cef0d32` · [字段定义](../../DATASET.md)*
