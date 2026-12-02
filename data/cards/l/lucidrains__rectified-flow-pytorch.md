# lucidrains/rectified-flow-pytorch

⭐ 491 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/lucidrains/rectified-flow-pytorch) · 个人维护

**Rectified Flow 及后续研究的 PyTorch 实现**

以 PyTorch 库形式实现 rectified flow 及多篇后续改进研究的算法，提供 RectifiedFlow、Reflow、Trainer 等类，Trainer 基于 accelerate；README 给出含 Unet 的使用示例、Oxford Flowers 快速训练脚本（train_oxford.py），并附 30 余篇相关论文的 BibTeX 引用（涵盖 flow matching、consistency model、策略梯度等方向）。面向需要在 PyTorch 中训练/实验流匹配生成模型的开发者与研究者，需通过 pip 安装。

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

- 实现 rectified flow 及多条后续改进路线（LSD flow、SoFlow、Mean Flow、UA Flow 等）
- 提供基于 accelerate 的 Trainer 训练封装
- 含 reflow 流程与 Oxford Flowers 示例训练脚本
- 收录 30 余篇相关论文的 BibTeX 引用

## 适用场景

- 在 PyTorch 中训练 rectified flow 生成模型
- 复现或实验 flow matching 相关论文方法
- 用示例脚本在 Oxford Flowers 上快速跑通流程

## 场景标签

`科研工具` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Implementation of rectified flow and some of its followup research / improvements in Pytorch
> L30: import torch

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/rectified-flow-pytorch 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-27", "2026-12-02"]
    y-axis "stars" 488 --> 492
    line [489, 490, 489, 491, 490, 491, 491]
```

2026-10-30 489 → 2026-12-02 491（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `49c68a7acf8e` · [字段定义](../../DATASET.md)*
