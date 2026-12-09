# AVISEngine/AVIS-Engine-Python-API

⭐ 23 · Python · 推送 2026-11-26 · [GitHub](https://github.com/AVISEngine/AVIS-Engine-Python-API) · [官网](https://AVISEngine.com) · 组织维护

**自动驾驶仿真软件 AVIS Engine 的 Python 控制与传感器数据接口库**

该仓库是 AVIS Engine（自动驾驶智能仿真软件）的 Python API 客户端库，通过 TCP（默认 127.0.0.1:25001）连接仿真器，提供 Car 类接口：控制油门与转向、读取距离传感器/雷达/摄像头数据与遥测（速度、位置）、配置相机参数、获取语义分割与深度相机输出。安装方式为 git clone 源码配合 requirements.txt，仿真器本体需从官网单独下载。MIT 许可，附带相机标定棋盘格工作流与版本更新日志。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Car 类接口：油门/转向控制与传感器、遥测数据读取
- 支持摄像头图像（OpenCV 兼容数组）、语义分割与深度相机
- 提供相机标定（棋盘格）功能与多仿真场景（赛道、城市）
- 本地 TCP 连接仿真器，默认端口 25001

## 适用场景

- 在仿真环境中开发与测试自动驾驶控制算法
- 采集相机、距离传感器等仿真数据用于机器学习实验
- 配置相机参数并做相机标定

## 场景标签

 · 领域:自动驾驶/仿真工具

## 证据(README 行号)

> L3: A Python API for AVIS Engine (Autonomous Vehicles Intelligent Simulation Software) - a robust simulation platform fo
> L11: AVIS Engine provides a realistic simulation environment for developing and testing autonomous vehicle algorithms. T

## 星数曲线

```mermaid
xychart-beta
    title "AVISEngine/AVIS-Engine-Python-API 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-09"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-04 23 → 2026-12-09 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `0a3bec0a8faa` · [字段定义](../../DATASET.md)*
