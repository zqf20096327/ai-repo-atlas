# iamaisim/ProjectAirSim

⭐ 983 · C++ · MIT · 推送 2026-12-22 · [GitHub](https://github.com/iamaisim/ProjectAirSim) · [官网](https://iamaisim.github.io/ProjectAirSim/) · 组织维护

**为自主系统开发者提供构建、训练与测试的仿真平台**

源自 Microsoft AirSim、由 IAMAI 维护的开源自主系统仿真平台，覆盖无人机、固定翼、无人地面车辆。仿真核心与 API 可在独立于引擎的轻量 Runtime 中运行，需要 3D 世界与渲染传感器时搭配 Unreal Engine 5。支持 Fast Physics、JSBSim、Simulink 物理模型，Simple Flight、PX4 SITL/HITL、ArduPilot SITL 飞控工作流，通过 Python/C++ 客户端库或 ROS 2 桥接入，传感器含相机、LiDAR、雷达、IMU、GPS 等。MIT 许可，公司另提供专业集成服务。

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

- 仿真核心可在无 Unreal Engine 的轻量 Runtime 中运行
- 支持 PX4 SITL/HITL、ArduPilot SITL 等飞控工作流
- 多物理引擎：Fast Physics、JSBSim、Simulink，可扩展自定义物理层
- Python/C++ 客户端库与 ROS 2 C++ 桥接

## 适用场景

- 仿真验证无人机自主降落与感知引导控制
- 在共享仿真中运行固定翼或多机集群
- 无渲染模式开发与测试控制器和 API
- 为风电机组巡检等任务搭建 Unreal 仿真环境

## 场景标签

 · 领域:自主系统/机器人仿真

## 证据(README 行号)

> L13: Project AirSim is an open-source, extensible, engine-independent simulation
> L66: - Connect autonomy software through Python and C++ client libraries or the ROS 2
> L145: 3. **Client libraries** expose network APIs for loading scenes, controlling

## 星数曲线

```mermaid
xychart-beta
    title "iamaisim/ProjectAirSim 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 955 --> 985
    line [957, 960, 959, 961, 966, 967, 968, 969, 971, 972, 973, 976, 977, 978, 979, 981, 982, 983]
```

2026-11-25 957 → 2026-12-24 983（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ff629ac70e1a` · [字段定义](../../DATASET.md)*
