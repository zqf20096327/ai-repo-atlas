# iamaisim/ProjectAirSim

⭐ 995 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/iamaisim/ProjectAirSim) · [官网](https://iamaisim.github.io/ProjectAirSim/) · 组织维护

**自主系统仿真平台：构建、训练与测试无人机等自主系统**

开源、可扩展、引擎无关的自主系统仿真平台，覆盖无人机、固定翼飞行器、无人地面车等载具。提供 Fast Physics、JSBSim、Simulink 多种物理模型，支持 Simple Flight、PX4（SITL/HITL）、ArduPilot SITL 飞控工作流，通过 Python/C++ 客户端库与 ROS 2 桥接连接自主软件栈。核心可运行于轻量 Runtime（无需 Unreal Engine），需要 3D 世界与渲染传感器时加载 Unreal Engine 5 插件。源码构建需要 CMake 3.15+ 与 C++17，主支持平台 Ubuntu 22.04。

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

- 支持 Unreal Runtime 无引擎运行与 Unreal 5 渲染两种宿主模式
- 支持 PX4 SITL/HITL、ArduPilot SITL 等飞控接入工作流
- 相机、LiDAR、雷达、IMU、GPS 等可配置传感器仿真
- 单机/多机仿真场景与 GPU LiDAR 360 度扫描

## 适用场景

- 在虚拟环境中测试无人机控制算法与自主软件栈
- 为 PX4/ArduPilot 飞控做软件在环或硬件在环仿真
- 模拟多机编队与可调天气条件下的飞行场景
- 从 Microsoft AirSim 迁移现有仿真工作流

## 场景标签

 · 领域:自主系统/机器人仿真

## 证据(README 行号)

> L13: Project AirSim is an open-source, extensible, engine-independent simulation
> L66: - Connect autonomy software through Python and C++ client libraries or the ROS 2
> L145: 3. **Client libraries** expose network APIs for loading scenes, controlling

## 星数曲线

```mermaid
xychart-beta
    title "iamaisim/ProjectAirSim 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 956 --> 998
    line [959, 961, 966, 967, 968, 969, 971, 972, 973, 976, 977, 978, 979, 981, 982, 983, 986, 987, 988, 995]
```

2026-12-01 959 → 2026-12-30 995（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `36dadb4bcc26` · [字段定义](../../DATASET.md)*
