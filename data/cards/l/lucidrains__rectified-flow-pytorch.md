# lucidrains/rectified-flow-pytorch

⭐ 491 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/lucidrains/rectified-flow-pytorch) · 个人维护

**研究者与开发者：PyTorch 实现的 rectified flow 及后续改进库**

以 PyTorch 库形式实现 rectified flow 及其后续研究改进（含 reflow、UA Flow、SoFlow、Mean Flow、Laplacian 多尺度 flow matching 等）。提供 RectifiedFlow/Trainer 接口与基于 accelerate 的训练器，附 Oxford Flowers 示例训练脚本，引用三十余篇相关论文。定位为生成建模算法实现库，用户需自行编写训练代码并自备数据与算力。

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

- Rectified Flow 及多项后续改进的 PyTorch 实现（reflow、UA Flow、SoFlow、Mean Flow 等）
- 基于 accelerate 的 Trainer 与 ImageDataset 训练流程
- 附 Oxford Flowers 示例训练脚本（train_oxford.py）
- BibTeX 引用 30 余篇 flow matching 相关论文

## 适用场景

- 在 PyTorch 中训练 rectified flow 生成模型
- 复现 flow matching 相关论文方法
- 在自己的数据集上试验图像生成训练流程

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: Implementation of rectified flow and some of its followup research / improvements in Pytorch
> L72:     title   = {Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow},

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/rectified-flow-pytorch 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-06", "2026-12-18", "2026-12-19"]
    y-axis "stars" 489 --> 493
    line [490, 491, 492, 491, 491]
```

2026-11-20 490 → 2026-12-19 491（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2e7075516d9e` · [字段定义](../../DATASET.md)*
