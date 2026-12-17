# ros-claw/rosclaw

⭐ 249 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/ros-claw/rosclaw) · [官网](https://rosclaw.io) · 组织维护 · 中文 README

**具身智能体的物理 AI 运行时：受控执行动作并沉淀经验**

ROSClaw 位于 AI 智能体与物理世界之间的双向运行时：将智能体意图经策略授权、资源仲裁后分派给驱动器，返回带证据的 ExecutionReceipt；验证后的物理经验进入记忆、可复用技能与演进流程。上接 Codex、Claude Code、OpenClaw、VLA 等客户端（MCP 接入），下连 ROS 2、仿真器、厂商 SDK 与机器人。核心守护进程 rosclawd 拥有动作授权、分派、取消与停止控制。当前为 Alpha，仅 UR5e 仿真路径等少数能力经系统测试验证，真实硬件执行尚无整仓验收声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Act→Verify→Remember→Evolve 双循环：动作出、经验回
- rosclawd 守护进程统一管理授权、租约、E-Stop 与执行回执
- 六种执行模式（FIXTURE/DRY_RUN/REPLAY/SIMULATION/SHADOW/REAL），REAL 缺省 fail-closed
- 上接多种智能体客户端（MCP），下连 ROS 2 与仿真器

## 适用场景

- 在 MuJoCo 仿真中体验具身智能体的受控动作执行
- 将编码类智能体（如 Codex、Claude Code）通过 MCP 接入机器人控制面
- 为实验室机器人部署记录执行证据并沉淀可复用技能

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L20: ROSClaw connects **AI agents and the physical world**. It turns agent intent
> L69: ROSClaw is the **Physical AI Runtime for Embodied Agents**: a bidirectional
> L72: knowledge. It complements agent frameworks and ROS 2 rather than replacing

## 星数曲线

```mermaid
xychart-beta
    title "ros-claw/rosclaw 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-26", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-17"]
    y-axis "stars" 238 --> 250
    line [239, 240, 241, 243, 244, 245, 248, 249, 249]
```

2026-11-18 239 → 2026-12-17 249（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `44400e91f570` · [字段定义](../../DATASET.md)*
