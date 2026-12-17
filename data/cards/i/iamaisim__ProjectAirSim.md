# iamaisim/ProjectAirSim

⭐ 979 · C++ · MIT · 推送 2026-12-14 · [GitHub](https://github.com/iamaisim/ProjectAirSim) · [官网](https://iamaisim.github.io/ProjectAirSim/) · 组织维护

**面向自主系统的开源仿真平台：构建、训练与测试无人机/车辆**

由 IAMAI 维护的 AirSim 后继开源仿真平台（MIT 许可），提供无人机、固定翼、无人地面车等自主系统的模块化仿真框架。仿真核心与 API 可在轻量 Runtime 中无渲染运行，也可配合 Unreal Engine 5 提供 3D 世界与渲染传感器。支持 Fast Physics、JSBSim、Simulink 物理，PX4 SITL/HITL、ArduPilot SITL 飞控工作流，通过 Python/C++ 客户端库和 ROS 2 桥接入自主软件栈。源码构建需 Unreal Engine 与 CMake 工具链，硬件要求主要由 Unreal 渲染负载决定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 轻量 Runtime 无需 Unreal Engine 即可运行物理、控制器与 API
- 支持 PX4 SITL/HITL、ArduPilot SITL 与手动控制工作流
- 相机、LiDAR、雷达、IMU 等 GPU 渲染传感器模拟
- Python/C++ 客户端库与 ROS 2 C++ 桥

## 适用场景

- 下载打包环境用 Python 控制无人机做仿真评估
- 为无人机集群或空中的士场景搭建多载具仿真
- 连接 PX4/ArduPilot 飞控做软件或硬件在环测试
- 将现有 AirSim 项目迁移到 Project AirSim

## 场景标签

 · 领域:机器人/自主系统仿真

## 证据(README 行号)

> L13: Project AirSim is an open-source, extensible, engine-independent simulation
> L66: - Connect autonomy software through Python and C++ client libraries or the ROS 2
> L138: 1. **Simulation libraries** provide the base infrastructure for defining robot

## 星数曲线

```mermaid
xychart-beta
    title "iamaisim/ProjectAirSim 星数(近 17 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17"]
    y-axis "stars" 949 --> 981
    line [951, 955, 957, 960, 959, 961, 966, 967, 968, 969, 971, 972, 973, 976, 977, 978, 979]
```

2026-11-18 951 → 2026-12-17 979（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a4a2277d4140` · [字段定义](../../DATASET.md)*
