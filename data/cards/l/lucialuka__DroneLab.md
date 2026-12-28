# lucialuka/DroneLab

⭐ 61 · Python · 推送 2026-12-27 · [GitHub](https://github.com/lucialuka/DroneLab) · [官网](https://dronelab-web.lucaf.me) · 个人维护 · 中文 README

**Mac/Web 端 3D 无人机仿真与在线强化学习训练平台**

DroneLab 提供 3D 物理仿真与在线强化学习训练环境：内置 92 种机器人设计、6 个手工场景及可加载真实地形与大气条件的 3D 地球选择器；支持拖入 URDF/SDF/MJCF/STEP/USD 等模型文件；可在本地 Mac 或 SSH 主机上训练自主飞行策略，提供 8 种奖励参数配置、中途接管，并导出数据集或 ONNX 模型。内置 AI 协作助手 Lucia 支持中英文自然语言编辑机器人、天气、障碍物与训练配置，提供 Plan/Auto/Full Auto 三档自主度。提供 Web 版与 macOS 原生应用两种使用方式。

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

- 92 种仿真就绪设计，含 Holybro X500 V2 等机型
- 3D 地球选择器加载真实地形与本地大气条件
- 本地或 SSH 主机在线 RL 训练，可导出数据集与 ONNX 模型
- AI 助手 Lucia 以中英文自然语言编辑场景与训练设置

## 适用场景

- 在浏览器中直接起飞默认 X500 无人机体验仿真
- 训练并导出适配特定部署环境的自主飞行策略
- 用自然语言让 AI 助手调整机体、天气与障碍物配置
- 导入自己的 URDF/MJCF 等模型文件进行仿真

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L24:  Pick a robot, spin the 3D Earth to any real-world location, fly live, and train autonomous policies — click the pr
> L32: - **Local and SSH Training & Export** — Train autonomous flight policies on your Mac or an SSH host. Tune eight rew

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/DroneLab 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 11 --> 65
    line [15, 24, 61]
```

2026-12-26 15 → 2026-12-28 61（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6a8703d0b9af` · [字段定义](../../DATASET.md)*
