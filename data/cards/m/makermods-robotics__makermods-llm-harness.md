# makermods-robotics/makermods-llm-harness

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/makermods-robotics/makermods-llm-harness) · [官网](https://www.makermods.ai/) · 组织维护

**让编码代理在硬件或仿真中驱动 MakerMods 机械臂的 harness**

面向 MakerMods 的 Metal/Maker 机械臂提供的代理控制层：核心机制是「代理即策略」，代理通过相机读取场景、执行动作、读取结果并再次决策，由 harness 保证每次运动经过桌面、禁区与关节限位检查。通过 `llm-harness py` 提供常驻 Python kernel、`kernel.queue` 流水线、`reachable` 批量可达性检查、`until="contact"` 接触式运动等加速手段。支持 MuJoCo 仿真与真实硬件（含 macOS USB 通道），提供 MCP 工具与内置模型循环两种接入方式，并以 Apache-2.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent-as-policy 闭环：看相机、动、读结果、再决策，每次运动经安全检查
- 常驻 Python kernel 与 queue 流水线，机械臂在模型思考时持续运动
- 三种接入方式：编码代理 CLI、MCP 工具、内置模型循环（--model）
- 仿真（--mujoco）与真实硬件双路径，真实会话可录制相机视频

## 适用场景

- 在 MuJoCo 仿真中让代理练习抓取放置任务
- 驱动真实 Metal 臂完成杯子放进托盘等桌面操作
- 通过 MCP 把机械臂动作暴露给自己的 agent 工具链

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Let a coding agent drive a MakerMods arm (Metal or Maker), on real hardware or in a simulator.
> L108: ## Connect an agent
> L119: For **GPT-6.3 Astra in Codex**, select the model in Codex and use the CLI. The simulator example above checks

## 星数曲线

```mermaid
xychart-beta
    title "makermods-robotics/makermods-llm-harness 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-04 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f73803ad4315` · [字段定义](../../DATASET.md)*
