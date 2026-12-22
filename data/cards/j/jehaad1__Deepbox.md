# jehaad1/Deepbox

⭐ 23 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/jehaad1/Deepbox) · [官网](https://deepbox.dev) · 个人维护

**给 JS/TS 开发者的张量、机器学习与数值计算工具库**

一个零运行时依赖的 TypeScript 库，覆盖张量运算、线性代数、DataFrame、统计、经典 ML、神经网络、数据集与绘图 13 个模块，同时提供 ESM 与 CommonJS 构建。API 仿照 NumPy、pandas、scikit-learn 和 PyTorch 设计，含 autograd、优化器与 transformers 等组件。张量可指定 cpu/webgpu/wasm 设备，WebGPU 后端以 WGSL 计算内核加速部分算子；未实现的设备算子抛出 DeviceError。要求 Node.js >= 22.12.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 13 个模块覆盖张量、线性代数、DataFrame、统计、ML、神经网络与绘图
- 支持 cpu/webgpu/wasm 三种后端，WebGPU 以 WGSL 内核运行矩阵乘、卷积等算子
- API 仿照 NumPy/pandas/scikit-learn/PyTorch，含 autograd 与 fit/predict/score 模式
- 附 SKILL.md 供编码 agent 阅读，随包安装在 node_modules 中

## 适用场景

- 在 Node.js 或浏览器中做张量运算与神经网络训练
- 用 TypeScript 处理表格数据与统计分析
- 通过 WebGPU 在前端设备上加速部分算子

## 场景标签

`模型训练` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L11: Deepbox is a TypeScript library for tensors, linear algebra, tabular data, machine learning, neural networks, stati
> L143: |`deepbox/nn`|Modules, layers, recurrent models, transformers, losses, training utilities, initialization|

## 星数曲线

```mermaid
xychart-beta
    title "jehaad1/Deepbox 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-23 23 → 2026-12-22 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ec55f346f957` · [字段定义](../../DATASET.md)*
