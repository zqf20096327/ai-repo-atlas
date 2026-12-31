# autonomous-ai/physical-ai

⭐ 696 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给 AI agent 提供机器人身体的开源机器人操作系统**

PhysicalAI 定位为机器人操作系统，通过五层架构（机器人、感知、知识、大脑、动作）将 AI agent 与机器人硬件连接：感知只上报事实，知识层汇总当前状态与记忆，大脑按反射（无需联网）、快速模型对话、慢速 agent 长任务三种速度工作，动作层在电机安全范围内执行。各层以 topic/service 消息机制通信。自带虚拟 Lamp 可在电脑上运行，支持 Claude Code、Codex 等 agent 和 Lamp、Reachy Mini 等机器人，提供 Python/JavaScript SDK、CLI 部署与在线 hackathon 环境。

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

- topic/service 消息机制解耦各层程序
- 三速大脑：反射、快速模型、慢速 agent 长任务
- 虚拟 Lamp 仿真环境，无需实体机器人即可开发
- Python 与 JavaScript SDK，支持 WebSocket 语言接入

## 适用场景

- 为机器人编写反射程序（如有人到来自动点头）
- 用编码 agent 给机器人做长任务
- 构建并发布仿真环境供他人解题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears,
> L52: - **Slow thinking** takes minutes. An agent, such as Claude Code or Codex, does a longer task and reports back.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 12 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 606 --> 704
    line [614, 617, 618, 653, 669, 674, 675, 677, 680, 683, 693, 696]
```

2026-12-17 614 → 2026-12-31 696（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d34c14efb5af` · [字段定义](../../DATASET.md)*
