# autonomous-ai/physical-ai

⭐ 617 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**为 AI agent 提供机器人身体的具身机器人操作系统**

PhysicalAI 定位为连接 AI agent 与机器人的开源操作系统：向 agent 提供视觉、听觉、语音与关节控制能力，向机器人提供感知、对话与行动的运行环境。架构由 pai-eyes/pai-voice/pai-body 等常驻程序通过 topics/services/actions 通信，程序可经 WebSocket 从笔记本或部署到机器人本体运行。支持 Claude Code、Codex、OpenClaw、Hermes 等 agent 与 Lamp、Reachy Mini、Unitree Go2-W 等硬件，并提供无硬件的虚拟灯模拟器。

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

- 支持 4 种 agent（Claude Code/Codex/OpenClaw/Hermes）接入机器人
- pai CLI 提供模拟器 pai sim，无需硬件即可开发
- Python 与 JavaScript SDK，支持任意语言经 WebSocket 通信
- 程序可部署到机器人本体运行（pai deploy）

## 适用场景

- 给桌面机器人编写感知、语音与动作程序
- 没有硬件时用虚拟灯学习机器人开发
- 把技能和程序部署到机器人上离线运行

## 场景标签

`语音 Agent` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L19: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears
> L108: **Programs** are the robot's apps, one job each: `pai-eyes` sees, `pai-voice` listens and speaks, `pai-body` moves

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-18"]
    y-axis "stars" 613 --> 618
    line [614, 617]
```

2026-12-17 614 → 2026-12-18 617（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `82bc9a27041d` · [字段定义](../../DATASET.md)*
