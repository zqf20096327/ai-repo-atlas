# Lamport-Robotics/lamport-os

⭐ 4 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Lamport-Robotics/lamport-os) · 组织维护

**让机器人通过运动与深度相机自学习身体模型的工具库**

面向未知机器人的一生成式标定系统：驱动各电机小幅动作，经深度相机观测，推断出关节、连杆拓扑与手部位置，全程不依赖 URDF、关节名或运动学先验。学习结果存为 npz 文件，可导出带网格的 URDF。之后通过 lamportos.Robot 以两套无关节接口驱动：供语言模型调用的 10 个工具（含 MCP server 与 HTTP serve 形式），以及供策略使用的 7 维 Steer 接口。支持 Feetech/Dynamixel 舵机加深度相机的实物路径、rosbridge 桥接，以及在 MuJoCo 仿真的 63 个机器人上运行；README 明确实物学习尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无 URDF/关节名前提下，通过运动+深度相机自学习关节与连杆模型
- 为语言模型提供 10 个工具，含 MCP server（stdin/stdout）与 HTTP 两种形式
- 7 维 Steer 接口使策略可跨机械臂迁移而无需改动
- MuJoCo Menagerie 中 63 个机器人全部完成学习，数据与提交号一并公开

## 适用场景

- 拿到一台陌生的舵机机械臂，不写标定代码直接学习其身体模型
- 把机器人作为 MCP 工具接入 Claude 等客户端进行语言控制
- 用统一 7 维接口在另一条机械臂上复用已有策略
- 在仿真中批量验证自模型学习流程后再上实物

## 场景标签

 · 领域:机器人/具身智能

## 证据(README 行号)

> L97: **Tools, for a model that talks.** Ten of them: `describe`, `look`, `where`, `reach`, `nudge`,
> L116: lamportos mcp   robot.npz my_robot:connect     # a Model Context Protocol server on stdin and stdout
> L126: **Seven numbers, for a policy that steers.** `lamportos.Steer` is the hand as the open robot

## 星数曲线

```mermaid
xychart-beta
    title "Lamport-Robotics/lamport-os 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `41339d86cd61` · [字段定义](../../DATASET.md)*
