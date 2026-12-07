# DiffSharp/DiffSharp

⭐ 617 · F# · BSD-2-Clause · 推送 2026-10-13 · [GitHub](https://github.com/DiffSharp/DiffSharp) · [官网](http://diffsharp.github.io) · 组织维护

**.NET/F# 可微分张量库：支持机器学习与优化中的自动微分**

DiffSharp 是一个支持可微分编程的张量库，面向机器学习、概率编程、优化等领域。特性包括嵌套与混合模式微分、常用优化器、模型组件与可微概率分布；采用 F# 函数式编程，API 命名与习惯接近 PyTorch，后端使用 LibTorch CUDA/C++ 张量并支持 GPU。支持 Linux、macOS、Windows，可在 Jupyter 与 Visual Studio Code 交互式笔记本中使用。README 为 1.0 开发分支，声明代码与功能不完整且可能变更；TorchSharp 后端当前仅开箱支持 x64 平台。安装信息指向外部文档页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 嵌套与混合模式自动微分
- 内置优化器、模型组件与可微概率分布
- PyTorch 风格 API，LibTorch CUDA/C++ 张量后端并支持 GPU
- 跨平台（Linux/macOS/Windows）并支持 Jupyter 交互式笔记本

## 适用场景

- 在 F#/.NET 环境中编写神经网络与梯度训练代码
- 概率编程与优化问题的可微分建模
- 在 Jupyter/VS Code 中交互式开展机器学习实验

## 场景标签

 · 领域:机器学习基础库

## 证据(README 行号)

> L8: DiffSharp is a tensor library with support for differentiable programming. It is designed for use in machine learnin
> L15: * PyTorch familiar naming and idioms, efficient LibTorch CUDA/C++ tensors with GPU support

## 星数曲线

```mermaid
xychart-beta
    title "DiffSharp/DiffSharp 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 616 --> 618
    line [617, 617]
```

2026-12-06 617 → 2026-12-07 617（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dd376304d50c` · [字段定义](../../DATASET.md)*
