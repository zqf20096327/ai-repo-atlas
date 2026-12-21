# dimensionalOS/dimos

⭐ 4,878 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dimensionalOS/dimos) · [官网](https://dimensional.org) · 组织维护

**机器人操作系统运行时，用自然语言与 agent 控制实体机器人**

Dimensional（dimOS）自称面向通用机器人的开源操作系统，提供运行时、SDK 与 CLI：原生支持导航、操作、感知、空间记忆与 agentic 控制等机器人原语，agent 通过工具调用这些原语并结合模型（VLA/LLM）驱动硬件。支持四足、人形、机械臂、无人机等平台及 RealSense、Livox 等传感器，提供 MuJoCo 仿真、录制回放（无需硬件）、Blueprints 模块编排、MCP 接入、dimTELE 浏览器遥操作与数据管理工具，Python 为主并经 LCM 支持多语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 dimos CLI 管理蓝图运行、状态检查、日志与 MCP 技能调用
- 支持 Unitree Go2/G1、xArm、DJI 无人机等多种硬件与 MuJoCo 仿真、录制回放
- Blueprints 通过 autoconnect 组合模块并以 Zenoh/LCM/DDS/ROS 2 等传输流连接
- dimTELE 基于 WebRTC 的浏览器/Quest 遥操作，机器人外呼 broker 无需开放入站端口

## 适用场景

- 在没有实体机器人的笔记本上回放或仿真四足导航与建图
- 用自然语言 agent 控制四足、机械臂或无人机执行任务
- 通过浏览器远程遥操作家中的机器人采集数据
- 作为 Python 库构建多模块机器人系统

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L33: Dimensional is the open-source operating system for general robotics. We are a runtime, SDK, and operating system t
> L180: The `dimos` CLI manages the full lifecycle — run blueprints, inspect state, interact with agents, and call skills 
> L236: A blueprint example that connects the image stream from a robot to an MCP-backed LLM agent for reasoning and actio

## 星数曲线

```mermaid
xychart-beta
    title "dimensionalOS/dimos 星数(近 10 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4809 --> 4884
    line [4815, 4826, 4838, 4845, 4854, 4858, 4864, 4872, 4877, 4878]
```

2026-12-12 4,815 → 2026-12-21 4,878（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9dce0dea3099` · [字段定义](../../DATASET.md)*
