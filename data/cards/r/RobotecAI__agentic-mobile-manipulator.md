# RobotecAI/agentic-mobile-manipulator

⭐ 54 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/RobotecAI/agentic-mobile-manipulator) · 组织维护

**在 AMD Ryzen AI 上端到端运行仓储机器人 agentic 操作演示**

面向仓储场景的自主移动操作机器人演示：在 ROS 2 仿真环境中，机器人根据人类自然语言指令执行仓储任务，检测洒漏、路径受阻等异常并作出响应。核心机制是 agent 编排典型机器人操作与导航栈：Qwen3-VL-4B-Instruct 负责巡检与感知，本地 LLM 负责规划、指令解析与对话，推理分布在 CPU、GPU（llama.cpp/Vulkan）与 Ryzen AI NPU（FastFlowLM）上，全部在本机完成。支持本地或云端卸载两种运行方式，提供 Docker Compose 快速启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 感知、规划与对话全部本地推理，覆盖 CPU/GPU/NPU
- 安全 VLM 运行于 NPU，GPU 留给 LLM 与感知模型
- Qwen3-VL-4B-Instruct 巡检感知 + 本地 LLM 规划解析
- Docker Compose 快速启动，仿真到真机硬件在环

## 适用场景

- 在 ROS 2 仿真中复现仓储自主机器人演示
- 在 Ryzen AI 平台上体验端侧具身 agentic AI
- 验证 agent 编排机器人导航与操作栈的方案

## 场景标签

`多智能体` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L17:  End-to-end local inference for embodied agentic AI in a ROS 2 simulation environment.
> L26: The demonstration features a fully autonomous warehouse robot capable of perception, reasoning, and natural languag
> L40: - Hardware platform: **AMD Ryzen™ AI** processor hosting robotics stack and embodied agentic AI multi-agent system

## 星数曲线

```mermaid
xychart-beta
    title "RobotecAI/agentic-mobile-manipulator 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-20", "2026-11-26", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 49 --> 55
    line [50, 51, 52, 53, 54, 54]
```

2026-11-12 50 → 2026-12-11 54（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `af6475c16842` · [字段定义](../../DATASET.md)*
