# rudra496/worldsim-ai

⭐ 17 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/rudra496/worldsim-ai) · [官网](https://rudrasarker.is-a.dev/worldsim-ai/) · 个人维护

**AI 驱动的世界/系统仿真平台：建模、预测并优化真实系统**

基于 Python + FastAPI + React 的 agent 仿真平台，对智慧城市、工厂、电网、物流等系统建模。核心机制：4 类 agent（车辆/人/机器/能源单元）在 2D 网格与图世界运行，PyTorch LSTM 做时序预测（无 PyTorch 时回退 NumPy），自编码器做异常检测，PPO/Q-learning 强化学习，仿真-预测-优化-修正的自适应闭环；支持 MQTT/文件/REST 实时数据接入、多节点分布式仿真、数字孪生同步（live/replay/hybrid）与 Three.js 3D 可视化。提供 Docker 一键启动、CLI 工具与 8 个内置演示场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 4 类 agent 的多智能体仿真，8 种区域类型与资源管理
- LSTM 时序预测 + 自编码器异常检测（PyTorch 可选，NumPy 回退）
- Gymnasium 兼容 RL 环境与自适应反馈闭环
- Three.js 交互式 3D 可视化与 REST/WebSocket API

## 适用场景

- 模拟智慧城市交通、工厂产线或能源调度的运行
- 为研究做可复现实验（固定种子、状态快照、多格式导出）
- 接入 IoT 传感器数据构建数字孪生镜像
- 游戏与创意叙事中的动态世界生成探索

## 场景标签

`多智能体` `强化学习` · 领域:Agent 开发

## 证据(README 行号)

> L11:  Model, predict, and optimize real-world systems — smart cities, factories, energy grids, logistics networks, and m
> L72: - **PyTorch LSTM predictor** — deep time-series forecasting (NumPy fallback when PyTorch unavailable)
> L76: - **Reinforcement learning** — Gymnasium-compatible environment with PPO/Q-learning agents

## 星数曲线

```mermaid
xychart-beta
    title "rudra496/worldsim-ai 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-15", "2027-01-02"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-04 16 → 2027-01-02 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d6978c296626` · [字段定义](../../DATASET.md)*
