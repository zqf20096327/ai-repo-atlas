# lucialuka/DroneLab

⭐ 158 · Python · 推送 2026-12-30 · [GitHub](https://github.com/lucialuka/DroneLab) · [官网](https://dronelab-web.lucaf.me) · 个人维护 · 中文 README

**面向无人机自主训练的 macOS 端 3D 物理仿真与在线 RL 平台**

DroneLab 是一个在 Mac 上运行的 3D 物理仿真与在线强化学习平台，用户可从 105 个机器人设计（含无人机、地面机器人、水面/水下载具）中选择，加载真实地形与本地大气条件，进行手动飞行或配置策略与奖励曲线进行在线 RL 训练，实时查看奖励曲线并导出数据集或 ONNX 模型到伴飞计算机。内置 Lucia AI 助手支持中英文指令编辑机器人与场景，本地命令在本地处理，开放式请求经 LucaGate 或用户自有 API key。提供 Web Studio、桌面 DMG、Homebrew 与 curl 安装方式；桌面应用为 ad-hoc 签名，未经 Apple 公证，首次启动可能被拦截。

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

- 105 个机器人设计，支持 URDF/SDF/MJCF/STEP/USD/PX4 等格式导入
- 在线 RL 训练，支持本地或 SSH 主机训练并导出 ONNX 模型
- Lucia AI 助手支持中英文自然语言编辑场景，提供 Plan/Auto/Full Auto 三档自主度
- 3D 地球选择真实位置加载地形、海深与本地气象条件

## 适用场景

- 训练适配特定部署环境的自主无人机策略
- 在真实地形场景中做无人机手动飞行练习
- 设计并调整机器人结构后直接仿真验证
- 海洋调查仿真（水下载具、声呐、能见度训练）

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L5: ## Fly, train, and reshape robots in a living 3D studio — right in your Mac.
> L25:  Pick a robot, spin the 3D Earth to a real-world location, fly live, and train autonomous policies. Click the previ
> L39: - ***Local and SSH Training & Export*** — Train on your Mac or an SSH host and check metrics in **Dataset** while t

## 星数曲线

```mermaid
xychart-beta
    title "lucialuka/DroneLab 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1 --> 172
    line [15, 24, 61, 147, 158, 158]
```

2026-12-26 15 → 2027-01-01 158（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `506c30e74a4a` · [字段定义](../../DATASET.md)*
