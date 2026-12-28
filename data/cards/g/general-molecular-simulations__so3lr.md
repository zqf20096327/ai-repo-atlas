# general-molecular-simulations/so3lr

⭐ 320 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/general-molecular-simulations/so3lr) · [官网](https://arxiv.org/abs/2611.06237) · 组织维护

**面向科研者的机器学习力场，用于反应性生物分子模拟**

预训练机器学习力场包，将 SO3krates 神经网络与通用对势力场结合，用于生物分子与反应性分子动力学模拟。模型覆盖 H 到 At（Z=1–85）全周期表元素，随包捆绑多个可选模型（tauri-m/l/s 及原版 so3lr）。提供命令行界面做几何优化、分子动力学与评估，也可作为 ASE calculator 在 Python 中调用。安装推荐 uv；GPU 走 CUDA/ROCm，CPU 提供 C++ 引擎。代码与旧版模型权重在 L149 起声明许可证。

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

- 模型覆盖 H 到 At（Z=1–85），捆绑 so3lr-tauri-m/l/s 多档模型
- 命令行支持几何优化、分子动力学、增强采样与 Hessian 等评估
- 可作为 ASE calculator 在 Python 中调用
- C++ CPU 引擎及多 GPU 运行选项

## 适用场景

- 对含反应过程的生物分子体系做分子动力学模拟
- 对周期表范围广的分子体系做几何优化与能量评估
- 在 ASE 工作流中集成机器学习力场计算
- 微调或从头训练自定义力场模型

## 场景标签

`科研工具` `微调` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L13: SO3LR - pronounced *Solar* - is a pretrained machine-learned force field for
> L49: SO3LR provides a command-line interface for geometry optimization, molecular

## 星数曲线

```mermaid
xychart-beta
    title "general-molecular-simulations/so3lr 星数(近 14 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28"]
    y-axis "stars" 300 --> 321
    line [301, 302, 303, 304, 307, 308, 310, 311, 313, 315, 318, 319, 320, 320]
```

2026-11-29 301 → 2026-12-28 320（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `86be92d47290` · [字段定义](../../DATASET.md)*
