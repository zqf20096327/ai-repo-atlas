# BeamNG/BeamNGpy

⭐ 413 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/BeamNG/BeamNGpy) · [官网](https://beamng.tech) · 组织维护

**为 BeamNG.tech 仿真器提供 Python 远程控制接口的官方库**

BeamNGpy 是 BeamNG 公司提供的官方 Python 库，通过客户端-服务器模式远程控制 BeamNG.tech 仿真器（学术与工业导向的 BeamNG.drive 分支）。支持逐车独立控制（转向、灯光、换挡）、配置仿真器自带的车辆 AI（寻路、跟车、轨迹跟随）、读取相机/深度相机/语义标注/Lidar/IMU/超声波等传感器数据（可模拟噪声）、获取路网与场景对象，并允许多客户端同时接入同一仿真。需另行获取并安装 BeamNG.tech，通过 BNG_HOME 环境变量指定路径；版本间兼容性有限，仅维护最新版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 远程控制仿真中每辆车的转向、灯光与换挡
- 配置仿真器自带 AI 实现寻路、跟车与自定义轨迹跟随
- 提供相机、深度、语义标注、Lidar、IMU、超声波等传感器数据，可模拟噪声
- 多客户端并行接入同一仿真实例

## 适用场景

- 搭建自动驾驶算法的仿真测试环境
- 在仿真中生成带标注的相机/Lidar 传感器数据
- 编写脚本批量控制车辆并分析仿真状态

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **BeamNGpy** is an official library providing a Python API to [BeamNG.tech][11],
> L36: Besides manual control, BeamNG.tech ships with its own AI to control vehicles.
> L87: Usage of BeamNGpy requires BeamNG.tech to be installed. For commercial use,

## 星数曲线

```mermaid
xychart-beta
    title "BeamNG/BeamNGpy 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 404 --> 414
    line [405, 406, 407, 408, 409, 410, 409, 410, 411, 413, 413]
```

2026-11-23 405 → 2026-12-22 413（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `2423390dd337` · [字段定义](../../DATASET.md)*
