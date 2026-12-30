# chessformer-lens/chessformer_lens

⭐ 15 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/chessformer-lens/chessformer_lens) · [官网](https://pypi.org/project/chessformer_lens/) · 个人维护

**面向 mech interp 研究者的国际象棋 Transformer 可解释性工具库与可视化器**

针对按格子分词的 Transformer 国际象棋模型（Maia-3、Leela Chess Zero BT4、DeepMind searchless 系列）的可解释性工具库：核心 engine.py 提供模型加载、hook、logit lens、注意力头消融与逐层值分析，同一引擎驱动三个前端——pywebview 原生应用、matplotlib 图形与 notebook 交互组件。应用内可对局并查看每步走法的注意力、logit 深度曲线及承载头/神经元，支持注意力头转向（如关闭 Leela 的 24 个对角线感知头得到对角盲模型）。按 MIT 许可发布，论文图表由本库生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个引擎核心（logit lens、head ablation、逐深度值）驱动三个前端
- 支持 Maia-3、Leela BT4、DeepMind searchless 三族模型，通过 adapter 机制可扩展
- 交互式应用可对弈并检查每步的注意力、logit 与承载神经元
- 提供对角盲 Leela 与骑士盲双胞胎模型用于演示与实验

## 适用场景

- 研究棋类 Transformer 的注意力头角色与特征形成机制
- 交互式转向单个注意力头并观察模型行为变化
- 为可解释性论文生成 matplotlib 图表
- 在线上应用中可视化分析棋局与模型走法策略

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: #### A Library for Mechanistic Interpretability of Transformer-Based Chess Models.
> L63: This repo's core is **one engine** with **three frontends**:
> L113: Maia-3, Leela BT4 and DeepMind's searchless models are supported. The first two treat each square as a token—which

## 星数曲线

```mermaid
xychart-beta
    title "chessformer-lens/chessformer_lens 星数(近 7 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-14", "2026-12-19", "2026-12-23", "2026-12-30"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 14, 15, 15]
```

2026-12-01 10 → 2026-12-30 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0fa82fc97bdc` · [字段定义](../../DATASET.md)*
