# Nova-chen151/SIM-CDPT

⭐ 12 · Python · Apache-2.0 · 推送 2026-03-30 · [GitHub](https://github.com/Nova-chen151/SIM-CDPT) · [官网](https://nova-chen151.github.io/simCDPT.github.io/) · 组织维护 · 中文 README

**交通仿真研究者：用因果驾驶模式迁移做可泛化的轨迹生成**

AAAI 2026 论文的源码实现：通过基于扩散的蒸馏将因果驾驶模式迁移到交通仿真中，以提升泛化性。提供数据准备脚本（将 Waymo Open Motion Dataset V1.2 tf_example 数据转为训练布局）、蒸馏训练（可配置教师模型或仅学生优化）、4 GPU 训练与闭环评估流程。环境基于 conda 重建并需从 Git 安装 Waymax，评估需指定 tf_example 数据与训练好的 checkpoint。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于扩散蒸馏的因果驾驶模式迁移方法实现
- 支持教师-学生蒸馏配置或仅学生优化
- 闭环评估并保存仿真结果
- 配套 Waymo 数据集的提取与转换脚本

## 适用场景

- 在 Waymo 运动数据集上复现论文的交通仿真实验
- 研究驾驶模式迁移与扩散蒸馏的泛化效果
- 基于 Waymax 做闭环交通仿真评估

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: > **Transferring Causal Driving Patterns for Generalizable Traffic Simulation with Diffusion-Based Distillation**
> L30: conda env create -n CDPT -f environment.yml

## 星数曲线

```mermaid
xychart-beta
    title "Nova-chen151/SIM-CDPT 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-20 12 → 2026-12-26 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `17ef1f4a999c` · [字段定义](../../DATASET.md)*
