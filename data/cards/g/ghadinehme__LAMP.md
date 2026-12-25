# ghadinehme/LAMP

⭐ 11 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/ghadinehme/LAMP) · [官网](https://ghadinehme.github.io/lamp.github.io/) · 组织维护

**参数可控 3D 形状生成研究框架：50 个样本即可训练并外推**

ICML 2026 论文 LAMP 的官方代码实现，为参数可控、可解释的 3D 形状生成提供三阶段流水线：对每个网格从共享锚点初始化过拟合一个 SIREN SDF 解码器，再在权重空间求解 SLSQP 仿射组合以满足参数目标，最后经 marching cubes 解码为网格。支持单参数扫描与多参数约束、±100% 训练范围外推、线性失配安全指标，以及基于物理代理的性能导向优化。面向科研与工程形态设计人员，需提供 .obj 网格与参数 CSV。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个样本过拟合一个 SDF 解码器，在共享权重空间做仿射混合合成新几何
- 50 个训练形状即可构建生成器，支持 ±100% 参数外推
- 线性失配指标在解码前标记越界外推请求
- 参数固定时可在权重空间单纯形上优化物理代理（如阻力系数）

## 适用场景

- 在少量车型网格上训练参数化形状生成器并做外推扫描
- 为飞机/车辆外形按目标参数（车长、顶高等）求解特定几何
- 在形状参数约束下做空气动力学代理优化

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L22: **LAMP** (Linear Affine Mixing of Parametric shapes) is a data-efficient framework for **controllable, interpretabl
> L24: The result is a generator that works with **as few as 50 training shapes**, supports **safe extrapolation up to ±10
> L37: Three stages: **(I)** overfit a per-mesh SIREN SDF decoder from a shared anchor initialization so the per-shape wei

## 星数曲线

```mermaid
xychart-beta
    title "ghadinehme/LAMP 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-07 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f68ef6cf679f` · [字段定义](../../DATASET.md)*
