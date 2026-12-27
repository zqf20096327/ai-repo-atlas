# lucialuka/DroneLab

⭐ 24 · Python · 推送 2026-12-26 · [GitHub](https://github.com/lucialuka/DroneLab) · [官网](https://dronelab-web.lucaf.me) · 个人维护 · 中文 README

**Mac/网页端无人机 3D 物理仿真与在线 RL 训练平台**

以浏览器与 macOS 原生应用两种形态运行的 3D 仿真工作室：内置 25+ 机器人模型（多旋翼、VTOL、固定翼、地面车辆、四足、人形、水下 ROV），可从 3D 地球选取真实地点生成地形场景，支持拖入 URDF/SDF/MJCF/STEP/USD 等模型文件。核心机制为工作室内的在线强化学习训练：实时查看奖励曲线与飞行轨迹、训练中人工接管示教，导出 JSONL/CSV/Parquet/NPZ/LeRobot 数据集或 ONNX 模型。AI Co-Pilot Lucia 通过自然语言改动机器人与场景参数，默认经免费 relay 连接，也可自接 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25+ 开箱机器人与 6 个手工场景、真实地形生成
- 在线 RL 训练，支持中逶人接管示教与奖励曲线实时查看
- 导出 JSONL/CSV/Parquet/NPZ/LeRobot 数据集或 ONNX 模型
- Lucia AI 副驾驶按 Plan/Auto/Full Auto 三档自主级别执行编辑

## 适用场景

- 训练适配特定部署环境的自主飞行策略
- 无人机教学与仿真飞行练习
- 生成强化学习训练数据集并导出模型

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L24:  Pick a robot, spin the 3D Earth to any real-world location, fly live, and train autonomous policies — click the pr
> L32: - **Zero-Friction Training & Export** — Train autonomous flight policies live in the studio, take over mid-flight t
> L49:  Take manual stick control anytime or kick off live autonomous training with real-time LiDAR rays and flight trails

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/DroneLab 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 14 --> 25
    line [15, 24]
```

2026-12-26 15 → 2026-12-27 24（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5de3f3ee10fb` · [字段定义](../../DATASET.md)*
