# le-liang/Multimodal-Wireless

⭐ 37 · Python · MIT · 推送 2026-11-09 · [GitHub](https://github.com/le-liang/Multimodal-Wireless) · [官网](https://le-liang.github.io/mmw/) · 组织维护 · 中文 README

**面向通信科研的无线多模态数据集扩展与回放工具包**

Multimodal-Wireless 数据集的配套工具包，提供环境配置脚本与流程，用于扩展或回放该数据集。工作流分三步：CARLA 定义场景并生成传感器数据与帧配置文件，Blender 结合 Mitsuba 渲染器重建首帧场景，Sionna RT 加载场景、逐帧移动车辆并计算多径分量生成信道。v1.1.0 通过复用静态场景逐帧更新动态车辆位姿，使生成时间减少约 95%，并降低中间场景存储开销。需要 Python 3.10 Conda 环境、Blender 4.3.2、CARLA 0.9.15 等外部软件配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CARLA + Blender/Mitsuba + Sionna RT 三步数据生成与信道计算流程
- v1.1.0 逐帧复用静态场景，总生成时间减少约 95%
- 支持场景回放：下载数据集后按教程复现
- 提供 YouTube/Bilibili 教程视频与数据集大陆镜像

## 适用场景

- 扩展 Multimodal-Wireless 数据集，生成新的 ISAC 场景信道数据
- 回放论文中已有的多模态无线场景用于研究复现
- 搭建通感一体化与车联网信道仿真实验环境

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L1: # Multimodal-Wireless Dataset: Extension and Replay Toolkit
> L3: This guide provides instructions on how to set up the environment and software needed to extend or replay the Multim
> L88: - CARLA: Define the scenario in CARLA via the config file and implement it via carla_main.py, which produces five s

## 星数曲线

```mermaid
xychart-beta
    title "le-liang/Multimodal-Wireless 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-16", "2026-12-18", "2026-12-26"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 37, 37]
```

2026-11-27 35 → 2026-12-26 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `8eb30591b698` · [字段定义](../../DATASET.md)*
