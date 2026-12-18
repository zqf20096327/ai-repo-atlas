# sahandsafizadeh/qeep

⭐ 53 · Go · MIT · 推送 2026-12-10 · [GitHub](https://github.com/sahandsafizadeh/qeep) · [官网](https://pkg.go.dev/github.com/sahandsafizadeh/qeep) · 个人维护

**Go 语言的深度学习框架：张量、自动微分与 CUDA 加速**

用 Go 实现的深度学习框架，提供多维张量及线性代数/统计运算、张量级自动微分（AutoGrad）、FC/BatchNorm/Dropout 等网络组件，以及基于 stream 包的声明式 API 定义神经网络；支持模型权重的保存与加载以用于推理或继续训练。通过 CUDA 获得加速，需 CUDA-capable GPU、CUDA Toolkit、C 工具链并启用 cgo，以 cuda build tag 运行。安装方式为 clone 仓库后经 Go modules 引用，附 MNIST 分类训练/保存/测试等示例。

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

- 多维张量与线性代数、统计运算
- 张量级自动微分（AutoGrad）
- CUDA GPU 加速，make cuda 构建 + cuda build tag 运行
- 声明式 stream API 与模型权重保存/加载

## 适用场景

- 在 Go 项目中定义和训练神经网络
- 在 GPU 上做张量高性能计算
- 训练后保存权重用于推理或继续训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L6: Welcome to **qeep** (pronounced /kēp/)! This project implements a **deep learning framework** in **_Go_**. It allows
> L11: - 🔁 _Automatic Differentiation_ (**AutoGrad**) for tensors.
> L12: - ⚡ _GPU Acceleration_ via **CUDA** for high-performance computations.

## 星数曲线

```mermaid
xychart-beta
    title "sahandsafizadeh/qeep 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-12-06", "2026-12-18"]
    y-axis "stars" 49 --> 54
    line [50, 52, 53, 53]
```

2026-11-19 50 → 2026-12-18 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e10824e329bf` · [字段定义](../../DATASET.md)*
