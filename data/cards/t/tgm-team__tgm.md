# tgm-team/tgm

⭐ 129 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/tgm-team/tgm) · [官网](https://tgm.readthedocs.io/en/latest/) · 组织维护

**时序图机器学习研究库：统一离散/连续时间图训练**

TGM 是面向时序图学习的研究库，为离散与连续时间图提供统一抽象，支持链接、节点和图级预测任务。采用三层架构：数据层提供时间排序的不可变图存储与快速时间切片，执行层通过 DataLoader 与 HookManager 编排邻居采样等数据变换，ML 层支持设备上批量计算。内置 TGB 等数据集与多种已实现方法（TGAT、TGN、GraphMixer 等），提供模块化 hook 框架。当前处于 beta 阶段，可能引入破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 Temporal API，支持连续时间与离散时间图及图离散化
- 模块化 hook 框架，标准化链接/节点/图级任务流程
- 内置 TGB 等数据集支持，附预打包示例脚本

## 适用场景

- 在动态图上训练链接预测模型
- 为新方法做快速原型验证并复用统一数据加载流程
- 在 TGB 基准数据集上跑标准预测任务

## 场景标签

`模型训练` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: TGM is a research library for temporal graph learning, designed to accelerate training on dynamic graphs while enab
> L17: It provides a unified abstraction for both discrete and continuous-time graphs, supporting diverse tasks across lin
> L25: - **Efficiency**: ~7.8× faster training and ~175× faster discretization vs. existing research libraries

## 星数曲线

```mermaid
xychart-beta
    title "tgm-team/tgm 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-15", "2026-12-24"]
    y-axis "stars" 124 --> 130
    line [125, 127, 128, 129, 129]
```

2026-11-25 125 → 2026-12-24 129（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c3563a396e9b` · [字段定义](../../DATASET.md)*
