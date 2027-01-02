# lucidrains/rectified-flow-pytorch

⭐ 491 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lucidrains/rectified-flow-pytorch) · 个人维护

**Rectified Flow 及后续研究的 PyTorch 实现库**

以 PyTorch 库形式实现 rectified flow 及其后续研究改进，包括 Unconstrained Alignment Flow、Laplacian 多尺度 flow matching、SoFlow、Split Mean Flow 等实现（L17-19），提供 RectifiedFlow、Reflow 及基于 accelerate 的 Trainer 等组件（L31-51），附 oxford flowers 训练示例（L56-65）与 Franka Panda 逆运动学实验（L72-73）。面向深度学习研究者与开发者，安装通过 pip 完成。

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

- 实现 rectified flow 及多篇后续研究（UA Flow、Laplacian flow matching、SoFlow、Mean Flow 等）
- 提供 RectifiedFlow/Reflow/Trainer 组件与基于 accelerate 的训练接口
- 附带 oxford flowers 快速训练示例与逆运动学实验脚本

## 适用场景

- 在 PyTorch 中训练 rectified flow 生成模型
- 复现或实验 flow matching 相关论文方法
- 将 flow matching 用于机器人策略或优化任务

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Implementation of rectified flow and some of its followup research / improvements in Pytorch
> L31: from rectified_flow_pytorch import RectifiedFlow, Unet

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/rectified-flow-pytorch 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-18", "2027-01-02"]
    y-axis "stars" 490 --> 493
    line [491, 492, 491, 491]
```

2026-12-04 491 → 2027-01-02 491（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1af20e98305a` · [字段定义](../../DATASET.md)*
