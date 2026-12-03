# snktshrma/ngps_flight

⭐ 51 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/snktshrma/ngps_flight) · 个人维护

**GNSS 拒止环境下无人机的视觉地理定位系统**

面向高空无人机在无 GPS 环境下的视觉地理定位系统：将下视相机图像与卫星参考图像进行深度学习特征匹配（LightGlue/SuperPoint），以 1-2 Hz 输出绝对位置估计，用于校正视觉惯性里程计漂移；可选 UKF 融合 NGPS、VIO 与 IMU 数据并输出给 ArduPilot EKF。另含基于 AKAZE 的轻量替代匹配节点。部署目标是 Jetson，需在容器内构建 TensorRT 引擎；README 声明仅限研究与教学用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LightGlue/SuperPoint 深度特征匹配相机图像与卫星参考图（1-2 Hz 绝对定位）
- UKF 融合 NGPS 绝对位置、VIO 相对位姿与 IMU 数据（10-20 Hz）
- ap_vo2 节点提供 AKAZE 经典特征的轻量地图匹配替代管线
- Jetson 容器内构建 TensorRT 引擎运行

## 适用场景

- 无人机在 GNSS 拒止环境下做绝对定位与 VIO 漂移校正
- 基于 ArduPilot 的非 GPS 导航飞行实验
- SITL 仿真中用卫星图像模拟相机进行定位算法测试

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L22: 📄 **Paper:** NGPS: GPS-Denied Aerial Geo-Localization and 2.5D Reconstruction via Deep Satellite Image Matching and
> L26: This codebase implements a visual geo-localization system for drones that matches down-facing camera images against

## 星数曲线

```mermaid
xychart-beta
    title "snktshrma/ngps_flight 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-26", "2026-12-02", "2026-12-03"]
    y-axis "stars" 45 --> 52
    line [48, 49, 46, 50, 49, 50, 51, 51]
```

2026-10-31 48 → 2026-12-03 51（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `dcc89bc4b460` · [字段定义](../../DATASET.md)*
