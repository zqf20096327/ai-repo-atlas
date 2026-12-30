# mikamikasuki/StreamingRUA

⭐ 87 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mikamikasuki/StreamingRUA) · [官网](https://arxiv.org/abs/2612.37232) · 个人维护

**给流式机器人 agent 的实时运动控制理论库**

StreamingRUA 提供全双工流式 robot-use agent 的理论与控制器：机械臂在 LLM 仍在思考、听或说时持续运动，每次指令计算一个动作还能服务的请求集合，保留最可能集合并留出最大裕度。工作与任意模型配合、无需训练，Panda 单回合规划 0.52 ms；提供 filter_command、Pulse、construct 等接口供已有控制器/VLA/MPC 接入，在 7 个仿真机械臂上验证。代码 MITNC-1.1，数据与图表 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次指令计算请求可达性边界，支持运动中途改指令
- filter_command/Pulse 接口可叠加在既有 VLA、MPC 控制器之上
- 在 Fetch、Sawyer、Panda、UR5e、IIWA、Kinova3、Jaco 七个仿真机械臂上验证
- 脚本可从发布数据重算论文 67 个数字

## 适用场景

- 研究 LLM 延迟下机器人实时控制的可复现性
- 给现有 VLA 或 MPC 控制器加中断与重规划保护
- 复现全双工语音模型驱动机械臂的仿真实验

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: **StreamingRUA** is a theory and a controller for **full-duplex streaming robot-use agents**: robots that move whil
> L119: **What is a streaming robot-use agent?** A robot-use agent (RUA) is an LLM that operates a robot. It is streaming 

## 星数曲线

```mermaid
xychart-beta
    title "mikamikasuki/StreamingRUA 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 57 --> 89
    line [59, 65, 71, 87, 87]
```

2026-12-25 59 → 2026-12-30 87（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `5a8f9ce8d9f6` · [字段定义](../../DATASET.md)*
