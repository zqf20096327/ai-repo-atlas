# lucialuka/DroneLab

⭐ 158 · Python · 推送 2026-12-30 · [GitHub](https://github.com/lucialuka/DroneLab) · [官网](https://dronelab-web.lucaf.me) · 个人维护 · 中文 README

**为自主无人机训练者提供 3D 物理仿真与在线 RL 训练平台**

DroneLab 是运行在 Mac 上的 3D 物理仿真与在线强化学习平台：内置 104 个机器人/飞行器设计、8 个手工场景与真实地形加载，支持 URDF/SDF/MJCF/STEP/USD 等模型导入；可在本机或 SSH 主机上训练自主飞行策略，调参 8 种 reward 配置并导出数据集或 ONNX 模型。内置 AI Co-Pilot Lucia 可用自然语言（中英文）编辑机器人、天气、障碍与训练设置，默认请求经 LucaGate 转发，也可填自己的 API key。桌面版以 DMG/Homebrew/curl 三种方式安装，macOS 12+。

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

- 104 个机器人设计，支持 URDF/SDF/MJCF/STEP/USD/PX4 文件拖入导入
- 本机或 SSH 主机在线 RL 训练，导出数据集与 ONNX 模型
- AI Co-Pilot Lucia 支持中英文指令编辑场景与训练设置，提供 Plan/Auto/Full Auto 三档自主度
- 6 种水面船与 9 种水下载具的海事仿真，含洋流与地形加载

## 适用场景

- 在真实地形与大气条件下训练无人机自主飞行策略
- 用自然语言快速调整机体设计、天气与障碍布置
- 把训练好的策略以 ONNX 导出部署到边缘设备
- 海事场景下水下/水面载具的巡检仿真与训练

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: ## Fly, train, and reshape robots in a living 3D studio — right in your Mac.
> L25:  Pick a robot, spin the 3D Earth to a real-world location, fly live, and train autonomous policies. Click the previ
> L39: - ***Local and SSH Training & Export*** — Train autonomous flight policies on your Mac or an SSH host. Tune eight r

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/DroneLab 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1 --> 172
    line [15, 24, 61, 147, 158]
```

2026-12-26 15 → 2026-12-31 158（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `98a76a8c5ac5` · [字段定义](../../DATASET.md)*
