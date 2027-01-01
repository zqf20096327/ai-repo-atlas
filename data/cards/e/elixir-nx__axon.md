# elixir-nx/axon

⭐ 1,696 · Elixir · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/elixir-nx/axon) · 组织维护

**Elixir 开发者的神经网络构建与训练库**

基于 Nx 的 Elixir 神经网络库，由三层 API 组成：函数式底层 API（激活、初始化、层、损失、指标）、高层模型创建 API（负责模型初始化与应用）以及受 PyTorch Ignite 启发的训练 API。各组件可独立使用；模型以 Elixir 结构体表示，可经任意 Nx 编译器或后端做 JIT/AOT 编译，并可转换为 TensorFlow Lite、ONNX 等格式；优化 API 由 Polaris 提供，且可独立用于任意可微目标函数。安装需先有 Elixir 环境，实际训练负载建议搭配 EXLA 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 函数式/模型创建/训练三层解耦 API，可独立使用
- 模型可经任意 Nx 编译器或后端 JIT/AOT 编译，并可转换为 TensorFlow Lite 与 ONNX
- 优化 API 基于 Polaris，可优化任意可微目标函数
- 提供 Axon.Display 等模型结构可视化工具

## 适用场景

- 用 Elixir 定义、初始化并训练神经网络模型
- 将模型导出为 ONNX 或 TensorFlow Lite 格式
- 在不依赖 Axon 模型的情况下用其优化 API 训练自定义目标函数

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Nx-powered Neural Networks for Elixir.
> L13: Axon provides abstractions that enable easy integration while maintaining a level of separation between each compon

## 星数曲线

```mermaid
xychart-beta
    title "elixir-nx/axon 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-24", "2027-01-01"]
    y-axis "stars" 1695 --> 1700
    line [1697, 1698, 1699, 1698, 1697, 1696, 1696]
```

2026-12-02 1,697 → 2027-01-01 1,696（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `05b9924853eb` · [字段定义](../../DATASET.md)*
