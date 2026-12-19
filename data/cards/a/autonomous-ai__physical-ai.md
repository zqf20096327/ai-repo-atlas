# autonomous-ai/physical-ai

⭐ 617 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给 AI agent 配身体、给机器人配心智的开源机器人操作系统**

PhysicalAI 定位为 agentic robotics 的开源操作系统：为 AI agent 提供眼睛、耳朵、语音与关节等身体接口，为机器人提供看、听、说、思考与行动能力。通过 `pai` CLI 与 Python/JavaScript SDK 编程，程序间以 topics/services/actions 三种方式通信；支持 Lamp、Intern、Reachy Mini、Unitree Go2-W 等机器人，无硬件时可启动虚拟台灯模拟。支持把技能与程序部署到机器人本机运行，需 Python 3.10+ 或 Node.js 22+。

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

- 提供 `pai` CLI 与 Python/JavaScript SDK 两类开发入口
- 程序间以 topics/services/actions 三种方式通信
- 支持 Lamp、Intern、Reachy Mini、Unitree Go2-W 多款机器人
- 提供 `pai sim` 虚拟台灯，无硬件也可运行

## 适用场景

- 让 Claude Code 等 agent 操控实体机器人
- 无硬件时用虚拟台灯学习机器人编程
- 为桌灯机器人开发语音、动作与主动触发的技能
- 把程序部署到机器人本机脱离笔记本运行

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L19: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears
> L108: **Programs** are the robot's apps, one job each: `pai-eyes` sees, `pai-voice` listens and speaks, `pai-body` moves
> L128: Python, JavaScript or any language over WebSocket.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 613 --> 618
    line [614, 617, 617]
```

2026-12-17 614 → 2026-12-19 617（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4eef7b014233` · [字段定义](../../DATASET.md)*
