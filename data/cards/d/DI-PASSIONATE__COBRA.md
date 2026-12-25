# DI-PASSIONATE/COBRA

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/DI-PASSIONATE/COBRA) · [官网](https://di-passionate.github.io/COBRA/) · 组织维护

**面向 RFIC 设计者的 AI 辅助电路优化工具**

COBRA 是开源 EDA 工具，用于 AI 辅助的射频集成电路（RFIC）设计优化。每个优化 trial 中，ORCA 构建的 ONNX 代理模型以毫秒级预测无源器件 S 参数，Vector fitting 将其转为 SPICE 子电路，Xyce 或 VACASK 执行仿真，Optuna 依据目标误差提出下一组设计；支持几何与网表参数联合优化、Palace 全波 EM 验证与再调优。提供 GUI、命令行与 Python 三种接口，共享同一 JSON 配置。需要 Python 3.11–3.13 及 Xyce 或 VACASK 外部仿真器。项目由德国 FAU 等机构团队在 DI-PASSIONATE 项目资助下开发，尚在积极开发中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ORCA ONNX 代理模型毫秒级预测 S 参数
- S 参数/电感/Q/噪声系数/谐波平衡等多目标，支持自定义公式
- Palace 全波 EM 仿真验证并可再调优
- GUI、命令行、Python 三接口共享 JSON 配置

## 适用场景

- 优化电感/变压器等无源器件的版图几何尺寸
- 在同一流程中联合优化网表元件值与版图
- 用全波 EM 仿真验证并回调优化结果
- 从 Hugging Face 浏览并下载共享代理模型

## 场景标签

 · 领域:电子设计自动化/射频电路

## 证据(README 行号)

> L19: **COBRA** is an open-source EDA tool for AI-assisted RFIC (RF integrated circuit) design. It optimizes a circuit to
> L30: - **Surrogates and fixed components** in one circuit: ORCA's ONNX models for geometries to optimize, Touchstone fil

## 星数曲线

```mermaid
xychart-beta
    title "DI-PASSIONATE/COBRA 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-25"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-25 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `3fdb7fd8dec4` · [字段定义](../../DATASET.md)*
