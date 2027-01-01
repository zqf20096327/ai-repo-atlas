# Arvin-Mohammadi/Delta-Robot-Motion-Planning-Method-Comparison

⭐ 16 · Python · 推送 2026-12-26 · [GitHub](https://github.com/Arvin-Mohammadi/Delta-Robot-Motion-Planning-Method-Comparison) · [官网](https://arxiv.org/html/2612.33169v1) · 个人维护

**Delta 并联机器人经典轨迹规划方法的实验对比研究**

面向 Delta 机器人的轨迹规划研究仓库：在假定三维空间中一组预定路径点的前提下，用多种经典方法生成轨迹，并在真实机器人上测试以展示位置精度的系统性差异。内容包含 Delta 机器人正/逆运动学的推导与数值求解（DeltaKinematics.py）、点对点插值、多点轨迹生成与模式生成三类轨迹生成方法，并逐一推导抛物线函数等方法的求解条件。配套多篇论文 DOI。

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

- 正/逆运动学推导与数值求解脚本 DeltaKinematics.py
- 点对点、多点路径与模式采样三类轨迹生成方法
- 归一化时间表示，输出供 PID 控制器使用的采样数组
- 配套多篇 IEEE/期刊论文 DOI

## 适用场景

- 为 Delta 机器人抓放任务选择轨迹生成方法
- 复现论文中的位置精度实验
- 学习并联机构运动学推导

## 场景标签

 · 领域:机器人学/轨迹规划

## 证据(README 行号)

> L6:  Delta Robot Trajectory Planning Experimental Study for Positional Accuracy
> L23: 	Delta robots' parallel kinematic structure and high operation speed makes them ideal for high-speed high-precision
> L30: This repository focuses on the trajectory planning stage, assuming a set of pre-determined points in 3D space, and 

## 星数曲线

```mermaid
xychart-beta
    title "Arvin-Mohammadi/Delta-Robot-Motion-Planning-Method-Comparison 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-26", "2027-01-01"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-23 15 → 2027-01-01 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2823b2ca51bc` · [字段定义](../../DATASET.md)*
