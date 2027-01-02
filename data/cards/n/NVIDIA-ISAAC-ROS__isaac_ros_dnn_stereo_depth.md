# NVIDIA-ISAAC-ROS/isaac_ros_dnn_stereo_depth

⭐ 163 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/NVIDIA-ISAAC-ROS/isaac_ros_dnn_stereo_depth) · [官网](https://developer.nvidia.com/isaac-ros-gems) · 组织维护

**为机器人提供 GPU 加速的 DNN 双目立体视差估计 ROS 2 包**

Isaac ROS 下的 DNN 双目立体深度估计包，包含 ESS 与 FoundationStereo 两个模型包及解码包，读取左右相机图像并生成稠密视差图，用于机械臂操作、避障导航、目标跟踪等机器人场景。提供 ROS 2 Lyrical 的 rosidl::Buffer/CUDA 缓冲区后端以减少 CPU 与加速器之间的数据拷贝，并给出 AGX Thor、AGX Orin、DGX Spark、x86_64 RTX 等平台的性能表。使用方式详见 Isaac ROS 官方文档。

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

- ESS 与 FoundationStereo 两个 DNN 双目模型包（isaac_ros_ess / isaac_ros_foundationstereo）
- 基于 rosidl::Buffer 的 CUDA 缓冲区后端，减少 CPU 与加速器间大负载拷贝
- 公开 AGX Thor/Orin、Orin Nano、DGX Spark、x86_64 RTX 5090/5070 的帧率与时延数据
- 与 Isaac ROS 5.2.0 兼容集成

## 适用场景

- 双目相机做稠密深度/视差估计供机器人导航避障
- 机械臂精确抓取操作中的深度感知
- 动态杂乱环境中的目标跟踪
- 在 Jetson 或 RTX GPU 上部署 ROS 2 深度学习感知管线

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: NVIDIA-accelerated, deep learned stereo disparity estimation
> L14: Deep Neural Network (DNN)–based stereo models have become essential for depth estimation because they
> L71: ## ROS 2 Native `rosidl::Buffer` Acceleration

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA-ISAAC-ROS/isaac_ros_dnn_stereo_depth 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-25", "2026-12-31", "2027-01-02"]
    y-axis "stars" 159 --> 164
    line [160, 161, 162, 163, 163]
```

2026-12-03 160 → 2027-01-02 163（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c6939aab6c1e` · [字段定义](../../DATASET.md)*
