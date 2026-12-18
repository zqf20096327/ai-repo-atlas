# elixir-nx/axon

⭐ 1,697 · Elixir · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/elixir-nx/axon) · 组织维护

**Elixir 开发者用 Nx 构建和训练神经网络**

基于 Nx 的 Elixir 神经网络库，由三部分组成：Functional API（defn 形式的激活、初始化、层、损失、指标等基础实现）、Model Creation API（模型初始化与应用）、Training API（受 PyTorch Ignite 启发的训练循环）。所有 API 解耦，可独立使用；优化 API 由 Polaris 提供。网络可经任意 Nx 编译器/后端做 JIT/AOT 编译，并可转换为 TensorFlow Lite 与 ONNX 格式。安装需 Elixir 环境，通过 mix 依赖引入，实用负载建议搭配 EXLA 编译器。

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

- 三层解耦 API：Functional / Model Creation / Training，可独立使用
- 基于 defn 实现，可用任意 Nx 编译器或后端加速
- 支持导出为 TensorFlow Lite 与 ONNX 格式
- 优化 API 依赖 Polaris，可优化任意可微目标函数

## 适用场景

- 在 Elixir 项目中定义、训练和运行神经网络
- 将模型转换为 ONNX/TensorFlow Lite 供其他平台使用
- 用 Training API 搭建带指标与事件处理的训练循环

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Nx-powered Neural Networks for Elixir.
> L13: Axon provides abstractions that enable easy integration while maintaining a level of separation between each compon

## 星数曲线

```mermaid
xychart-beta
    title "elixir-nx/axon 星数(近 9 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1696 --> 1700
    line [1699, 1697, 1698, 1697, 1698, 1699, 1698, 1697, 1697]
```

2026-11-19 1,699 → 2026-12-18 1,697（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `abe9eb5e86c1` · [字段定义](../../DATASET.md)*
