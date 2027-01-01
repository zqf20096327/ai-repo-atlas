# yogeshhk/MidcurveNN

⭐ 45 · TeX · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yogeshhk/MidcurveNN) · 个人维护

**研究者项目：用神经网络求 2D 闭合多边形的中线**

研究型仓库，探索用神经网络计算二维闭合多边形 midcurve 的问题，含三条独立并行路线：几何方法（Set Transformer、EquiCollapse）、图像编码-解码方法（UNet、pix2pix 等）、文本/LLM 方法。以 Claude Code 作为共同研究者的工作方式记录了思路提议与评估流程。README 明确列出各路线的局限（仅少量测试形状、单种子、历史数据存在 train/test 泄漏），并勘误了已发表论文中的损失表数值。运行需 conda 环境与 Python 3.10，MIT 许可，目前处于搁置状态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三条并行方法路线：图像/GAN、图网络、文本/LLM
- 几何深度学习模型 EquiCollapse 从轮廓图预测中线图
- 公开勘误：历史精度数据存在 train/test 泄漏，损失表数值无效
- 提供 viXra、CAD 会议/期刊、IEEE Xplore 等论文与报告链接

## 适用场景

- 研究 2D 多边形中线/中轴的神经计算方法
- 查找编码-解码与图网络在几何问题上实验失败的记录
- 作为 MS/PhD 研究选题的起点材料

## 场景标签

 · 领域:计算几何/科研

## 证据(README 行号)

> L14: MidcurveNN is a project aimed at solving the challenging problem of finding the midcurve of a 2D closed shape using
> L28: > **Status (December 2026): three independent tracks, each with its own `run.py`; geometry comes first.**
> L42: > **EquiCollapse** (`src/geometry_based/methods/equi_collapse/`) is a geometric deep learning model that predicts t

## 星数曲线

```mermaid
xychart-beta
    title "yogeshhk/MidcurveNN 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-28", "2027-01-01"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-12-02 44 → 2027-01-01 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1d0d7bfab189` · [字段定义](../../DATASET.md)*
