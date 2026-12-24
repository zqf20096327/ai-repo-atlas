# Matnay/Sensor_Fusion_Object_Detection_KPIT

⭐ 39 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Matnay/Sensor_Fusion_Object_Detection_KPIT) · 个人维护

**ROS 上的相机/LiDAR/雷达融合目标检测与分类管线**

在 ROS Noetic 与 TensorFlow 2 上实现的 nuScenes 数据集多传感器融合检测管线：nuscenes2bag 将场景转为 rosbag，LiDAR 与雷达分别栅格化为 BEV 图像，融合分类节点做时间同步并以早融合 CNN 输出 car/pedestrian 标签，另有基于 Faster R-CNN Inception v2 的 LiDAR BEV 检测节点发布 Detection2DArray。融合分类权重需自行训练，README 未附带预训练权重；GPU 为可选项。对应一篇 Springer 2022 论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LiDAR/雷达 BEV 栅格化与早融合 CNN 分类（car/pedestrian）
- Faster R-CNN Inception v2 检测节点发布 vision_msgs/Detection2DArray
- nuscenes2bag 将 nuScenes 场景转换为 ROS bag
- 提供节点训练脚本与单元测试

## 适用场景

- 在 nuScenes mini 数据集上复现多传感器融合检测管线
- 研究相机/LiDAR/雷达早融合的分类效果
- 基于 ROS 话题搭建自动驾驶感知实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Camera, LiDAR and radar fusion for object classification and detection on the
> L34:  `car` or `pedestrian`.
> L37:  annotated image.


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e57077251f3a` · [字段定义](../../DATASET.md)*
