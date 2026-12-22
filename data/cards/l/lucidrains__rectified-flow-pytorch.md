# lucidrains/rectified-flow-pytorch

⭐ 491 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lucidrains/rectified-flow-pytorch) · 个人维护

**PyTorch 版 rectified flow 生成建模库及后续改进实现**

以 PyTorch 库形式实现 rectified flow 及其多篇后续研究/改进（如 Mean Flow、SoFlow、一致性流匹配、Laplacian 多尺度流匹配等），提供 RectifiedFlow、Reflow、Trainer 等接口，Trainer 基于 accelerate 构建；附 oxford flowers 示例训练脚本与 Franka Panda 逆运动学实验。面向深度学习研究者与工程师，用于训练流匹配生成模型；README 以代码示例和引用文献为主，未提供预训练模型或服务化部署说明。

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

- 提供 RectifiedFlow、Reflow 与基于 accelerate 的 Trainer 接口
- 实现 rectified flow 的多篇后续研究（Mean Flow、SoFlow、一致性流匹配等）
- 附 oxford flowers 快速训练示例与 IK 实验脚本

## 适用场景

- 训练流匹配/rectified flow 生成模型
- 复现论文中的 flow matching 改进方法
- 将 flow 匹配用于逆运动学等优化任务实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of rectified flow and some of its followup research / improvements in Pytorch
> L45: With a `Trainer` based on `accelerate`

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/rectified-flow-pytorch 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-06", "2026-12-18", "2026-12-22"]
    y-axis "stars" 489 --> 493
    line [490, 491, 492, 491, 491]
```

2026-11-23 490 → 2026-12-22 491（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e8d977d13f5f` · [字段定义](../../DATASET.md)*
