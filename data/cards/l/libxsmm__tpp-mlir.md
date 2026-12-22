# libxsmm/tpp-mlir

⭐ 167 · MLIR · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/libxsmm/tpp-mlir) · [官网](https://arxiv.org/abs/2404.15204) · 组织维护

**用 MLIR 为线性代数自动选择张量处理原语的实验项目**

基于 MLIR 的实验项目，目标是自动为线性代数选择最佳 Tensor Processing Primitives。仓库提供 out-of-tree MLIR dialect、类似 opt 的 pass 操作工具，以及可执行并基准测试 MLIR kernel 的 runner 工具；另含在 MLIR 内使用 LIBXSMM 的配方，其他工具可通过其驱动这些 pass。面向编译器与 HPC/深度学习内核开发者，需自行构建 LLVM/MLIR，依赖项由构建系统自动获取，可选 OpenMP 启用多线程，提供 Conda 环境配置方案。项目原名为 tpp-sandbox。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- out-of-tree MLIR dialect 与 opt 类 pass 操作工具
- runner 工具执行并基准测试 MLIR kernel
- 构建系统自动获取 libxsmm 与 libxsmm-dnn 依赖
- 可选 OpenMP 支持多线程运行

## 适用场景

- 探索在 MLIR 中自动生成线性代数内核的编译流程
- 执行并基准测试基于 TPP 的 MLIR kernel
- 在 MLIR 集成 LIBXSMM 的高性能原语

## 场景标签

 · 领域:AI 编译器/高性能计算

## 证据(README 行号)

> L3: This is an experiment in using MLIR to automatically select the best Tensor Processing Primitives for linear algebra
> L5: This repository contains an out-of-tree MLIR dialect as well as an `opt`-like tool to operate on that dialect and a 

## 星数曲线

```mermaid
xychart-beta
    title "libxsmm/tpp-mlir 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-22"]
    y-axis "stars" 165 --> 168
    line [166, 167, 167]
```

2026-11-23 166 → 2026-12-22 167（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d106ec06c00a` · [字段定义](../../DATASET.md)*
