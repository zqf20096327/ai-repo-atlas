# RobotecAI/agentic-mobile-manipulator

⭐ 53 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/RobotecAI/agentic-mobile-manipulator) · 组织维护

**ROS 2 仿真中的移动操作机器人端侧 AI 演示**

面向仓库机器人场景的端到端演示：自主移动操作机器人在 ROS 2 + O3DE 仿真环境中完成感知、推理、自然语言指令理解、异常检测（洒漏/路径阻挡）与任务执行。全部推理在 AMD Ryzen AI 计算平台上本地完成：LFM2-VL 视觉语言模型负责感知与安全检查（NPU 上运行 FastFlowLM），gpt-oss-20b 本地 LLM 负责规划、指令解析与对话（llama.cpp/Vulkan）。Agent 系统调度既有机器人操控与导航栈。提供 Docker Compose 快速启动，也可将推理卸载到云端；Robotec.ai 资产 gems 采用 CC BY-NC 40 许可。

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

- CPU/GPU/NPU 分工的端侧本地推理：安全 VLM 跑 NPU（FastFlowLM），LLM 与感知 VLM 跑 GPU（llama.cpp/Vulkan）
- Agent 编排传统机器人操控与导航栈，使用现成通用模型加仿真微调
- 硬件在环仿真镜像真实部署，支持仿真到硬件迁移
- 支持本地运行或云端卸载两种推理方式

## 适用场景

- 在仿真中验证自然语言控制的仓库机器人任务
- 评估端侧 VLM/LLM 在机器人平台上的部署
- 构建感知-推理-操控一体化的具身智能原型

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L17:  End-to-end local inference for embodied agentic AI in a ROS 2 simulation environment.
> L26: The demonstration features a fully autonomous warehouse robot capable of perception, reasoning, and natural languag
> L43: - Local inference across **CPU, GPU (llama.cpp / Vulkan) and the AMD Ryzen™ AI NPU (FastFlowLM)** — the safety VLM 

## 星数曲线

```mermaid
xychart-beta
    title "RobotecAI/agentic-mobile-manipulator 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-20", "2026-11-26", "2026-12-05", "2026-12-06"]
    y-axis "stars" 49 --> 54
    line [50, 51, 52, 53, 53]
```

2026-11-06 50 → 2026-12-06 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c8cdfc4c4a08` · [字段定义](../../DATASET.md)*
