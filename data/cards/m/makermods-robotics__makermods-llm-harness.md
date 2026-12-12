# makermods-robotics/makermods-llm-harness

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/makermods-robotics/makermods-llm-harness) · [官网](https://www.makermods.ai/) · 组织维护

**让编码智能体驱动 MakerMods 机械臂（实体或仿真）的控制层**

面向 MakerMods 的 Metal/Maker 机械臂提供的 LLM 智能体运行框架：以「智能体即策略」方式让 Codex、Claude Code 等编码智能体通过相机图像感知、执行动作并根据结果决策，循环完成抓放等任务。安全机制包括每次运动对桌面、禁区与关节限位的检查；性能机制包括常驻 Python 内核、动作流水线排队、整计划可达性一次校验、接触检测与每机器人速度限制。支持 MuJoCo 仿真与实体硬件，通过 pip 从 GitHub 安装，Apache-2.0 许可。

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

- 编码智能体以相机图像为输入循环感知—执行—决策，驱动实体或仿真机械臂
- 常驻 Python 内核与 kernel.queue 流水线，机械臂运动与模型推理重叠进行
- 每次运动检查桌面、禁区与关节限位；支持 reachable 批量校验与 until=contact 接触检测
- 三种接入方式：CLI（llm-harness py/op）、MCP 工具、内置模型循环

## 适用场景

- 在 MuJoCo 仿真中让编码智能体完成机械臂抓放任务
- 连接实体 Metal/Maker 机械臂执行桌面操作
- 通过 MCP 将机械臂操作作为工具暴露给智能体

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Let a coding agent drive a MakerMods arm (Metal or Maker), on real hardware or in a simulator.
> L84: |A coding agent (Claude Code, Codex) runs the CLI|`llm-harness py` and `llm-harness op` against `llm-harness serve`

## 星数曲线

```mermaid
xychart-beta
    title "makermods-robotics/makermods-llm-harness 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-12"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2026-12-12 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `1e728e0528b6` · [字段定义](../../DATASET.md)*
