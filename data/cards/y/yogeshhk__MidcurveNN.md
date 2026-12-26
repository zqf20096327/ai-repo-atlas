# yogeshhk/MidcurveNN

⭐ 44 · TeX · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yogeshhk/MidcurveNN) · 个人维护

**用神经网络求 2D 闭合多边形中曲线的科研项目**

MidcurveNN 是一个研究项目，用三条并行技术路线（图像编码-解码、图/几何深度学习、文本/LLM）求解 2D 闭合多边形的中曲线变换。README 详述各 track 状态与已知限制：旧版结果存在训练/测试泄漏，已发表损失表被声明无效；各 track 独立 run.py，数据与结果记录在共享数据目录和 RESULTS 文件。面向几何/深度学习研究者与 MS/PhD 学生，安装走 git clone 加 conda 环境创建。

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

- 三条并行技术路线：图像（7 种方法）、几何图（含 EquiCollapse）、文本/LLM
- README 明示旧版精度数字存在训练/测试泄漏并更正已发表损失表
- 各 track 独立 run.py 与结果文件，共享 .dat/.mid 数据集
- 作为 MS/PhD 研究课题提供提案，欢迎学生与合作者

## 适用场景

- 研究 2D 闭合形状的中曲线/中轴线学习化提取
- 复现或扩展图像、图、LLM 三类中曲线方法
- 以此为基础开展几何深度学习方向的学位课题

## 场景标签

 · 领域:计算几何/深度学习科研

## 证据(README 行号)

> L12: MidcurveNN is a project aimed at solving the challenging problem of finding the midcurve of a 2D closed shape using
> L26: > **Status (December 2026): three independent tracks, each with its own `run.py`; geometry comes first.**
> L30: > | Geometry | `src/geometry_based/` | Set transformer: one criterion narrowly missed. EquiCollapse: first results,

## 星数曲线

```mermaid
xychart-beta
    title "yogeshhk/MidcurveNN 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 43 --> 45
    line [44, 44]
```

2026-11-27 44 → 2026-12-26 44（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `32253452948d` · [字段定义](../../DATASET.md)*
