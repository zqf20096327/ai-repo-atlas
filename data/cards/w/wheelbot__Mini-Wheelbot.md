# wheelbot/Mini-Wheelbot

⭐ 51 · C · 推送 2026-12-09 · [GitHub](https://github.com/wheelbot/Mini-Wheelbot) · 组织维护

**面向学习型控制研究的平衡轮式独轮机器人试验台**

一个反应轮平衡独轮机器人硬件项目，作为学习型控制的试验台：系统不稳定、偏航动力学高度非线性、含非完整驱动与离散接触切换。可利用双轮从任意初始姿态自行站立，支持重复实验的自动环境复位。仓库提供 PCB 原理图、可视化网格、运行于 Buildroot Linux 的 C++20 库、系统辨识与键盘控制的 Python 脚本、基于 Acados 的动力学仿真，以及 STM32 微控制器软件。附带 ICRA 2025 论文引用信息与使用该硬件的论文列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 反应轮平衡独轮机器人，学习型控制试验台
- 可从任意初始姿态自行站立，支持自动环境复位
- 仓库含 PCB 原理图、C++20 库、Python 脚本、仿真与 STM32 软件
- 配套 ICRA 2025 论文及多篇使用该硬件的研究论文

## 适用场景

- 搭建学习型控制算法的实物实验平台
- 研究非线性偏航动力学与平衡控制
- 复现论文中的平衡、翻转与铰接驾驶实验

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4: unicycle robot** designed as a testbed for learning-based control.
> L35: - **PCB Schematics**: PCBs used on the Mini Wheelbot
> L37: - **Wheelbot-Lib**: C++20 code running on the Mini Wheelbots Buildroot Linux

## 星数曲线

```mermaid
xychart-beta
    title "wheelbot/Mini-Wheelbot 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-10", "2026-12-21"]
    y-axis "stars" 48 --> 52
    line [49, 50, 51, 51]
```

2026-11-22 49 → 2026-12-21 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `23a10dc46dcd` · [字段定义](../../DATASET.md)*
