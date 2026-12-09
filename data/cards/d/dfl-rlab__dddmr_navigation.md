# dfl-rlab/dddmr_navigation

⭐ 620 · C++ · BSD-3-Clause · 推送 2026-12-07 · [GitHub](https://github.com/dfl-rlab/dddmr_navigation) · 组织维护

**面向移动机器人的开源 3D 自主导航与语义 SLAM 套件**

端到端 ROS 2 3D 导航栈，覆盖建图、定位、感知、路径规划、控制器与导航集成，面向多层建筑、坡道、楼梯等复杂 3D 环境，支持轮式 AMR、四足与人形机器人。包含 3D SLAM 与位姿图、3D MCL 定位、点云标记/清除感知、多层全局/局部规划及多种运动学（差速、阿克曼、腿式等）支持；在距离图像上运行 TensorRT YOLO 语义分割以剔除动态物体。依赖 ROS 2 Humble/Jazzy 与 LiDAR/NVIDIA Jetson 硬件环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多雷达融合的统一距离图像 3D SLAM 管线
- 免相机的 TensorRT YOLO 距离图像动态物体剔除
- 3D 蒙特卡洛定位与多层点云地图导航
- 支持差速/阿克曼/全向/腿式等多种运动学

## 适用场景

- 让四足机器人在多层楼内自主爬楼梯导航
- 在多层建筑中做 3D SLAM 建图与定位
- 在坡道和狭窄通道上做 3D 避障与规划

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L15: **`dddmr_navigation`** (3D Mobile Robot Navigation) is an end-to-end ROS 2 3D navigation stack engineered for compl
> L18: > `dddmr_navigation` is built to solve challenges beyond traditional 2D navigation stacks like Nav2—including multi
> L40: ### 🧹 Clean Maps — Camera-Free YOLO Dynamic Object Removal (TensorRT)

## 星数曲线

```mermaid
xychart-beta
    title "dfl-rlab/dddmr_navigation 星数(近 16 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09"]
    y-axis "stars" 597 --> 622
    line [599, 600, 601, 602, 603, 604, 605, 607, 608, 610, 611, 616, 618, 619, 620, 620]
```

2026-11-10 599 → 2026-12-09 620（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `7dc450593102` · [字段定义](../../DATASET.md)*
