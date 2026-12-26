# Source-Robotics/PAROL6-Desktop-robot-arm

⭐ 3,753 · HTML · CERN-OHL-S-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/Source-Robotics/PAROL6-Desktop-robot-arm) · [官网](https://docs.source-robotics.com/PAROL-docs/) · 组织维护

**开源 3D 打印 6 轴桌面机械臂：提供全套自制资料**

PAROL6 是一款 3D 打印的 6 轴桌面机械臂开源硬件项目，机械设计、控制软件与 GUI 参照工业机器人的方式构建，标称参数为 6 自由度、408 mm 臂展、0.5–1 kg 负载、0.1 mm 重复定位精度。仓库提供打印件 STL、逐件带购买链接的 BOM、装配说明 PDF、打印参数表、PlatformIO 控制板固件、URDF 与 MuJoCo 模型，以及 Commander 软件、Python API、ROS 2 与 MoveIt 等编程入口。硬件采用 CERN-OHL-S-2.0 许可，固件采用 GPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | CERN-OHL-S-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仓库包含 STL 打印件、BOM、装配说明与打印参数表等完整自制资料
- 提供 URDF 与 MuJoCo 仿真模型
- 支持 Commander 软件、Python API、ROS 2 与 MoveIt 编程
- 提供 SSG-48、MSG、气动与真空等多种末端夹爪选项

## 适用场景

- 自己打印零件并组装一台 6 轴桌面机械臂
- 用 ROS 2 / MoveIt 或 Python API 对机械臂做运动规划编程
- 在 MuJoCo 中对机械臂进行仿真
- 为机械臂加装不同类型的末端夹爪

## 场景标签

 · 领域:机器人/开源硬件

## 证据(README 行号)

> L25:  PAROL6 is a high-performance 3D-printed desktop robotic arm. The design approach of PAROL6 was to be similar
> L40: |**Program it**|Commander software (tested PCs) · Waldo Commander (community) · Python API (legacy) · ROS 2 and Mov

## 星数曲线

```mermaid
xychart-beta
    title "Source-Robotics/PAROL6-Desktop-robot-arm 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3492 --> 3776
    line [3515, 3517, 3520, 3521, 3524, 3528, 3533, 3538, 3539, 3541, 3545, 3549, 3556, 3559, 3563, 3567, 3571, 3573, 3578, 3583, 3590, 3597, 3599, 3634, 3736, 3749, 3753]
```

2026-11-27 3,515 → 2026-12-26 3,753（+238）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `871da57a1db6` · [字段定义](../../DATASET.md)*
