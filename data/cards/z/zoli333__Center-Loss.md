# zoli333/Center-Loss

⭐ 14 · Python · 推送 2026-12-09 · [GitHub](https://github.com/zoli333/Center-Loss) · 个人维护

**复现 Center Loss 论文的 PyTorch 实现**

对 Wen et al. ECCV 2016 Center Loss 论文的 PyTorch 复现项目：提供 CenterLoss 模块、LeNet++ 模型与在 MNIST 上以 softmax(NLL)+center loss 联合训练的完整流程。中心更新支持两种模式——各自 SGD 优化器（默认）与论文 Eq.4 更新规则；附带 lambda 扫描脚本、类着色特征可视化、对比图生成与 pytest 单元测试，并给出与论文图 2/图 3 的对照结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CenterLoss 模块含论文 Eq.4 中心更新规则
- 两种中心更新模式（sgd / paper）可切换对比
- lambda 扫描与 4 面板对比图生成
- MNIST 复现结果与论文图 2/图 3 对照展示

## 适用场景

- 学习或复现 Center Loss 论文实验
- 在 MNIST 上对比不同 lambda 下特征分布
- 为自己的特征学习模型借用 CenterLoss 模块实现

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: PyTorch implementation of the Center Loss article:
> L8: LeNet++ with a 2D feature layer, trained on MNIST with softmax (NLL) loss + center loss.

## 星数曲线

```mermaid
xychart-beta
    title "zoli333/Center-Loss 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-07 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `daf11fa0e688` · [字段定义](../../DATASET.md)*
