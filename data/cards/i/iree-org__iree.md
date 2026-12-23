# iree-org/iree

⭐ 4,061 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/iree-org/iree) · [官网](http://iree.dev/) · 组织维护

**面向 ML 模型的 MLIR 编译器与运行时工具链**

基于 MLIR 的端到端编译器和运行时，将机器学习模型 lowering 到统一 IR，可部署于数据中心也可满足移动/边缘设备的约束。以 PyPI 包（iree-base-compiler、iree-base-runtime、iree-base-core）与 GitHub 稳定版/nightly 版发布；项目为 LF AI & Data Foundation sandbox 项目，社区提供 Discord、邮件列表等沟通渠道，代码以 Apache 2.0（含 LLVM 例外）许可发布。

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

- 基于 MLIR 的端到端编译器与运行时，模型 lowering 到统一 IR
- 覆盖数据中心到移动/边缘的部署尺度
- 提供 PyPI 包与 GitHub 稳定/nightly 发布渠道
- LF AI & Data Foundation sandbox 项目

## 适用场景

- 将训练好的 ML 模型编译部署到移动或边缘设备
- 为数据中心场景编译运行机器学习模型
- 参与 MLIR/编译器生态的研究与开发

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L4: pronounced as "eerie") is an MLIR-based end-to-end
> L5: compiler and runtime that lowers Machine Learning (ML) models to a unified IR
> L6: that scales up to meet the needs of the datacenter and down to satisfy the

## 星数曲线

```mermaid
xychart-beta
    title "iree-org/iree 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23"]
    y-axis "stars" 4022 --> 4064
    line [4025, 4027, 4030, 4032, 4034, 4035, 4036, 4041, 4043, 4044, 4043, 4044, 4047, 4048, 4049, 4047, 4046, 4050, 4051, 4053, 4056, 4059, 4061]
```

2026-11-24 4,025 → 2026-12-23 4,061（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `1022e4ee0ee1` · [字段定义](../../DATASET.md)*
