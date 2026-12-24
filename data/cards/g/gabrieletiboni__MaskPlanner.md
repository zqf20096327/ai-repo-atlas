# gabrieletiboni/MaskPlanner

⭐ 33 · TypeScript · 推送 2026-12-20 · [GitHub](https://github.com/gabrieletiboni/MaskPlanner) · [官网](https://gabrieletiboni.github.io/MaskPlanner/) · 组织维护

**从 3D 点云生成多条长程路径的深度学习模型（喷涂等机器人任务）**

MaskPlanner 是一个完全数据驱动的框架：从自由曲面 3D 物体的点云直接预测局部路径段，并通过同时推断 path masks 将段分组为多条完整路径，单次前向传播兼顾局部几何与全局任务需求。发表于 IEEE T-RO，在机器人喷涂场景中对未见物体达到 99% 以上的覆盖率，并在 6-DoF 喷涂机器人上完成真实验证。注意：本仓库仅托管项目网站，训练与推理代码已迁移至 github.com/vandal-lab/MaskPlanner，安装、预训练模型需前往新仓库获取。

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

- 从 3D 点云单次前向生成多条长程路径（路径段 + path mask 分组）
- 任务无关设计，论文报告喷涂场景覆盖率超过 99%
- 在 6-DoF 喷涂机器人上完成真实环境验证，路径可直接执行

## 适用场景

- 为自由曲面 3D 物体快速生成喷涂或焊接类的覆盖路径
- 机器人轨迹规划研究中作为数据驱动基线并与下游轨迹优化配合使用

## 场景标签

 · 领域:机器人/运动生成

## 证据(README 行号)

> L1: # MaskPlanner: a Framework for 3D Learning-Based Object-Centric Motion Generation and Applications to Robotic Spray 
> L9: *Abstract:* Object-Centric Motion Generation (OCMG) plays a key role in a variety of industrial applications—such as
> L19:  This repository only hosts the project website. The MaskPlanner training and inference code is now maintained at g

## 星数曲线

```mermaid
xychart-beta
    title "gabrieletiboni/MaskPlanner 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-25 33 → 2026-12-24 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0004cd4df3c8` · [字段定义](../../DATASET.md)*
