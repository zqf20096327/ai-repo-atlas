# iree-org/iree

⭐ 4,063 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/iree-org/iree) · [官网](http://iree.dev/) · 组织维护

**面向数据中心到边缘部署的 MLIR 端到端机器学习编译器与运行时工具包**

IREE（Intermediate Representation Execution Environment）是基于 MLIR 的端到端编译器与运行时，将机器学习模型降低到统一 IR，向上可扩展到数据中心需求，向下可满足移动与边缘部署的约束。项目已加入 LF AI & Data Foundation（sandbox 阶段），提供 GitHub 稳定版与 nightly 发布，编译器与运行时以 PyPI 包（iree-base-compiler / iree-base-runtime / iree-base-core）分发，支持从源码构建，社区通过 Discord、邮件列表与 GitHub issues 协作。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 MLIR 的端到端编译器与运行时，输出统一 IR
- 覆盖数据中心到移动/边缘的部署伸缩范围
- 编译器与运行时通过 PyPI 包发布，另有稳定与 nightly GitHub release
- LF AI & Data Foundation sandbox 项目

## 适用场景

- 将机器学习模型编译到统一 IR 后部署到移动或边缘设备
- 在数据中心环境中运行编译后的机器学习负载
- 基于 MLIR 进行编译器与代码生成相关研究

## 场景标签

 · 领域:机器学习基础设施/编译器

## 证据(README 行号)

> L3: IREE (**I**ntermediate **R**epresentation **E**xecution **E**nvironment,
> L4: pronounced as "eerie") is an MLIR-based end-to-end
> L5: compiler and runtime that lowers Machine Learning (ML) models to a unified IR
> L6: that scales up to meet the needs of the datacenter and down to satisfy the
> L7: constraints and special considerations of mobile and edge deployments.

## 星数曲线

```mermaid
xychart-beta
    title "iree-org/iree 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 4024 --> 4066
    line [4027, 4030, 4032, 4034, 4035, 4036, 4041, 4043, 4044, 4043, 4044, 4047, 4048, 4049, 4047, 4046, 4050, 4051, 4053, 4056, 4059, 4061, 4063]
```

2026-11-25 4,027 → 2026-12-24 4,063（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2a71f7796b8e` · [字段定义](../../DATASET.md)*
