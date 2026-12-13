# nextpyp/cet_pick

⭐ 10 · Python · BSD-3-Clause · 推送 2026-12-10 · [GitHub](https://github.com/nextpyp/cet_pick) · [官网](https://nextpyp.app/milopyp/) · 组织维护

**冷冻电镜断层成像的蛋白颗粒定位挖掘框架**

MiLoPYP 是面向冷冻电子显微镜断层成像（cryo-ET）数据的对比学习框架，分两步工作：探索步学习 3D 大分子的嵌入空间并将相似结构聚类，投影到 2D/3D 用于观察整个数据集的分子结构分布；精炼步基于探索步选出的样本训练模型定位蛋白质，无需人工标注。可独立运行，也可通过 nextPYP 运行（标注为 coming soon）。面向冷冻电镜领域的科研用户，用于分子模式可视化与颗粒定位。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需人工标注的两步分子模式发现与蛋白定位流程
- 学习 3D 大分子嵌入空间并投影为 2D/3D 可视化
- 支持独立运行或通过 nextPYP 运行（coming soon）

## 适用场景

- 在 cryo-ET 数据集中发现并可视化大分子结构的分布
- 无需标注地对蛋白质颗粒进行自动定位
- 整数据集层面的分子模式探索

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L3: MiLoPYP is a dataset-specific contrastive learning-based framework that enables two-step fast molecular pattern visu
> L5: MiLoPYP can be run as a standalone application or through nextPYP (coming soon).

## 星数曲线

```mermaid
xychart-beta
    title "nextpyp/cet_pick 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-12 10 → 2026-12-13 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `ff7030df1662` · [字段定义](../../DATASET.md)*
