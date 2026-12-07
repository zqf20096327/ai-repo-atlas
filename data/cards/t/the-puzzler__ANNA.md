# the-puzzler/ANNA

⭐ 50 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/the-puzzler/ANNA) · [官网](https://the-puzzler.github.io/blog/beautiful-on-the-inside/) · 个人维护

**组织网络内部表征的正则化方法 PyTorch 实现**

ANNA（激活最近邻对齐）是一种正则化器：每层对激活做 batch 归一化与 L2 归一化后，将样本拉向网络自行选择的 k 近邻，邻居数随深度递减；不使用教师网络、方差下限或防坍缩项。仓库提供 CPPN 图像合成与 grokking（x/y mod 97，2 层 transformer）两组实验的复现脚本、与 UFO 基线的对比结果表、对称性/图像误差指标及训练过程帧渲染。以 pip 安装依赖后运行 bash 脚本复现结果。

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

- 无需外部模型：每层 batch 归一化 + L2 归一化 + kNN 拉近（k 随深度递减）
- 提供 CPPN 图像、Cat、grokking 三组实验的复现脚本与结果表
- 与 UFO 选择性自编码器基线做逐种子配对对比，附 Wilcoxon 检验
- 512 锚点/步，λ 前 1k 步关闭、2k 步升至满强度

## 适用场景

- 复现论文中的表征组织与对称性实验
- 在 CPPN 或 grokking 任务上对比 ANNA 与 UFO 正则化效果
- 研究 grokking 现象中注意力/MLP 表征的作用

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: ANNA organises a network's internal representations without an external model. In each layer it:
> L16: loss  = task + λ · mean over layers l, anchors a, b ∈ kNN_l(a) of ‖ẑ_a − ẑ_b‖²

## 星数曲线

```mermaid
xychart-beta
    title "the-puzzler/ANNA 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 39 --> 51
    line [40, 46, 47, 50, 50]
```

2026-11-30 40 → 2026-12-07 50（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3da2fa9d5cb4` · [字段定义](../../DATASET.md)*
