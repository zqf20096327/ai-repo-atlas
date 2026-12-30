# lucialuka/DroneLab

⭐ 147 · Python · 推送 2026-12-29 · [GitHub](https://github.com/lucialuka/DroneLab) · [官网](https://dronelab-web.lucaf.me) · 个人维护 · 中文 README

**面向无人机开发者的 Mac/网页端 3D 仿真与在线强化学习训练平台**

DroneLab 提供 3D 物理仿真与在线强化学习环境：内置 92 个无人机/机器人设计、6 个手工场景与可定位真实地形的 3D 地球加载器；用户可实时飞行、选择策略与奖励档（8 种 reward profiles）训练自主飞行策略，并将数据集或 ONNX 模型导出。支持 Mac 本地或 SSH 主机训练，原生 App 运行于 macOS 12+ 并内置仿真引擎，也可直接在浏览器打开网页版。AI Co-Pilot Lucia 支持中英文指令编辑机器人、天气、障碍与训练设置，默认请求经 LucaGate，也可用自有 API key。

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

- 92 个无人机/机器人设计，支持导入 URDF/SDF/MJCF/STEP/USD/PX4 等自定义模型
- 在线强化学习训练，实时查看奖励曲线，导出数据集或 ONNX 模型
- 3D 地球选点加载真实地形、海深与本地大气条件
- Lucia AI Co-Pilot 支持本地命令与中英文自然语言场景编辑，三档自主级别

## 适用场景

- 在仿真环境中训练无人机自主飞行策略并导出 ONNX 模型
- 按真实地点的地形与天气条件搭建训练场景
- 用自然语言快速调整机身、天气与障碍布置
- 浏览器中直接试飞默认无人机，无需安装

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: ## Fly, train, and reshape robots in a living 3D studio — right in your Mac.
> L36: - **Local and SSH Training & Export** — Train autonomous flight policies on your Mac or an SSH host. Tune eight rew
> L53:  Take manual control or use the training readiness checks to choose a policy and reward profile for your robot and 

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/DroneLab 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 160
    line [15, 24, 61, 147]
```

2026-12-26 15 → 2026-12-30 147（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `cacaf8e28d81` · [字段定义](../../DATASET.md)*
