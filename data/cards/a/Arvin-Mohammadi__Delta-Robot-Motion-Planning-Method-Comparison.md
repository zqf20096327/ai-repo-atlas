# Arvin-Mohammadi/Delta-Robot-Motion-Planning-Method-Comparison

⭐ 16 · Python · 推送 2026-12-26 · [GitHub](https://github.com/Arvin-Mohammadi/Delta-Robot-Motion-Planning-Method-Comparison) · [官网](https://arxiv.org/html/2612.33169v1) · 个人维护

**Delta 并联机器人轨迹规划方法的实验对比研究**

围绕 3 自由度 Delta 机器人点对点轨迹规划的研究型仓库：推导正/逆运动学约束方程并实现于 DeltaKinematics.py，逐节给出抛物线法、梯形法、S 曲线法的数学推导，采用归一化时间简化计算；生成的轨迹经采样后交给 PID 控制器，并在真实机器人上测试定位精度差异。仓库同时汇总作者多篇 Delta 机器人相关论文（DOI/arXiv 链接），并附演示视频。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Delta 机器人正/逆运动学的数值求解实现（DeltaKinematics.py）
- 覆盖抛物线、梯形、S 曲线三种点对点轨迹生成方法及完整数学推导
- 轨迹在真实机器人平台上进行定位精度实验验证
- 汇总多篇相关论文的 DOI 与 arXiv 链接

## 适用场景

- 学习 Delta 并联机器人运动学建模与轨迹插值推导
- 为拾放操作选择轨迹规划方法前参考实验数据
- 复现基于 PID 控制器的轨迹跟踪实验

## 场景标签

 · 领域:机器人/科研

## 证据(README 行号)

> L3:  Paper
> L25: 	Delta robots' parallel kinematic structure and high operation speed makes them ideal for high-speed high-precision
> L32: This repository focuses on the trajectory planning stage, assuming a set of pre-determined points in 3D space, and 

## 星数曲线

```mermaid
xychart-beta
    title "Arvin-Mohammadi/Delta-Robot-Motion-Planning-Method-Comparison 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-23 15 → 2026-12-27 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `85f2140c5283` · [字段定义](../../DATASET.md)*
