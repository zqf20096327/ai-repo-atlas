# huhuhu301/Cross-View-Semantic-Injection-and-Sparse-Dual-Path-Token-Mixer-for-3-D-Object-Detection

⭐ 22 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/huhuhu301/Cross-View-Semantic-Injection-and-Sparse-Dual-Path-Token-Mixer-for-3-D-Object-Detection) · [官网](https://github.com/huhuhu301/Cross-View-Semantic-Injection-and-Sparse-Dual-Path-Token-Mixer-for-3-D-Object-Detection/blob/main/docs/SHOWCASE.md) · 个人维护

**基于 OpenPCDet 的 LiDAR 三维目标检测模型 RV-SDTM 实现**

在 OpenPCDet 框架上实现的 RV-SDTM 模型，将 range-view 上下文与 voxel 几何结合用于 LiDAR 3D 目标检测，面向远距离与遮挡场景。提供 Waymo、nuScenes、Argoverse 2、KITTI 四个数据集的数据准备脚本、配置文件、多 GPU 训练与官方评测命令及固定种子复现流程。训练在 NVIDIA A10/A100 上验证，推理在 RTX 4090 上测试，需从源码克隆并编译 CUDA 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Waymo、nuScenes、AV2、KITTI 四个数据集的数据准备、训练与评测
- 提供固定种子、多 GPU 的可复现训练命令与结果表
- 提供不下载数据集的安装验证脚本
- 附 Waymo 场景的检测可视化视频与长距离/遮挡对比图

## 适用场景

- 在自动驾驶点云数据集上训练与复现 3D 目标检测模型
- 研究 range-view 与 voxel 表示结合的检测方法
- 对远距离或遮挡目标的 LiDAR 检测进行实验分析

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: RV-SDTM brings range-view context and voxel geometry together for LiDAR 3D
> L133: Clone the repository, create the environment, and compile the required CUDA

## 星数曲线

```mermaid
xychart-beta
    title "huhuhu301/Cross-View-Semantic-Injection-and-Sparse-Dual-Path-Token-Mixer-for-3-D-Object-Detection 星数(近 7 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-08"]
    y-axis "stars" 10 --> 23
    line [11, 14, 16, 19, 21, 22, 22]
```

2026-11-30 11 → 2026-12-08 22（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2fc2a4dd7952` · [字段定义](../../DATASET.md)*
