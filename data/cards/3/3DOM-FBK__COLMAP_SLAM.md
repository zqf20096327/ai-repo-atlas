# 3DOM-FBK/COLMAP_SLAM

⭐ 313 · C++ · 推送 2026-12-22 · [GitHub](https://github.com/3DOM-FBK/COLMAP_SLAM) · 组织维护

**基于 COLMAP 的深度学习视觉 SLAM 系统**

构建在 colmap-odometry 之上的视觉 SLAM，由三个并行模块组成：里程计（支持 ORB、SIFT、ALIKED、XFeat、SuperPoint 局部特征的立体/单目视觉里程计）、基于 NetVLAD GPU 检索并做几何验证的回环检测、以及用 GTSAM 融合里程计、回环和可选 GNSS 的位姿图优化。仓库含 C++（含 GUI 与 EuRoC 测试）、Python 和 ROS（计划中）三个版本，colmap-odometry 以固定 0.2.1 标签的 git 子模块形式引入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三模块并行架构：视觉里程计、NetVLAD 回环检测、GTSAM 位姿图优化
- 局部特征可选 ORB、SIFT、ALIKED、XFeat 或 SuperPoint
- 可选融合 GNSS 的位姿图优化
- 提供 C++（Docker）与 Python 两种使用路径

## 适用场景

- 自动驾驶场景中的视觉里程计与定位
- 需要回环检测的视觉 SLAM 实验
- 结合 GNSS 与视觉观测做位姿图融合优化

## 场景标签

 · 领域:机器人/计算机视觉

## 证据(README 行号)

> L5: COLMAP-SLAM is a visual SLAM built on colmap-odometry. It is made of three modules that run in parallel:
> L7: - **Odometry:** stereo or mono visual odometry from colmap-odometry. The local features are ORB, SIFT, ALIKED, XFeat

## 星数曲线

```mermaid
xychart-beta
    title "3DOM-FBK/COLMAP_SLAM 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-31", "2027-01-01"]
    y-axis "stars" 311 --> 314
    line [312, 313, 313]
```

2026-12-02 312 → 2027-01-01 313（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0d5f9a4ba23c` · [字段定义](../../DATASET.md)*
