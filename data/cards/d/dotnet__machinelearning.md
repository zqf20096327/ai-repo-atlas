# dotnet/machinelearning

⭐ 9,359 · C# · MIT · 推送 2026-12-09 · [GitHub](https://github.com/dotnet/machinelearning) · [官网](https://dot.net/ml) · 组织维护

**面向 .NET 的跨平台开源机器学习框架**

ML.NET 是面向 .NET 生态的跨平台开源机器学习框架，让 .NET 开发者在不依赖 Python/R 的情况下构建、训练、部署和使用自定义模型。功能覆盖文件与数据库数据加载、数据变换及多种机器学习算法，支持分类、预测、异常检测等场景；并可调用 TensorFlow 与 ONNX 模型以扩展场景。主包 Microsoft.ML 基于 .NET Standard 2.0，通过 NuGet 安装；运行于 Windows/Linux/macOS，支持 ARM64 与 Apple silicon（部分功能有限制）。由 .NET 基金会项目、随 .NET 大版本每年发布一次。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 .NET 应用内训练与推理自定义模型，无需 Python/R
- 内置多种算法，覆盖分类、预测、异常检测
- 可消费 TensorFlow 与 ONNX 模型
- 跨平台支持 Windows/Linux/macOS，含 ARM64 与 Apple silicon

## 适用场景

- 在现有 .NET 应用中直接集成模型训练与预测
- 用 C# 处理文本情感分析等常见 ML 场景
- 复用已有 TensorFlow/ONNX 模型做 .NET 端推理

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: ML.NET is a cross-platform open-source machine learning (ML) framework for .NET.
> L5: ML.NET allows developers to easily build, train, deploy, and consume custom models in their .NET applications withou
> L9: You can also consume both TensorFlow and ONNX models within ML.NET which makes the framework more extensible and exp

## 星数曲线

```mermaid
xychart-beta
    title "dotnet/machinelearning 星数(近 16 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9358 --> 9365
    line [9362, 9361, 9362, 9364, 9363, 9364, 9363, 9362, 9363, 9364, 9363, 9361, 9362, 9360, 9359, 9359]
```

2026-11-12 9,362 → 2026-12-11 9,359（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `f29c7f3b7515` · [字段定义](../../DATASET.md)*
