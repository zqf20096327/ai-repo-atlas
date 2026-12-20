# autonomous-ai/physical-ai

⭐ 618 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给 AI agent 接上机器人身体的机器人操作系统**

PhysicalAI 是一个连接 AI agent 与实体机器人的开源机器人操作系统：内置 pai-eyes、pai-voice、pai-body 等程序负责看、听、说、动，用户程序通过 topics/services/actions 三种通信方式与其交互。支持接入 Claude Code、Codex、OpenClaw、Hermes 等 agent，支持 Lamp、Intern、Reachy Mini、Unitree Go2-W 等机器人；无硬件时可用 pai sim 虚拟机器人（部分功能需 API key）。提供 CLI、Python SDK、JavaScript SDK，程序可用 WebSocket 以任意语言接入，并支持 pai deploy 将程序部署到机器人本机运行。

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

- 通过 topics/services/actions 三种机制连接用户程序与机器人内置程序
- 支持 Python（3.10+）、JavaScript（Node 22+）SDK 及 WebSocket 任意语言接入
- pai sim 提供无硬件的虚拟 lamp，pai deploy 支持把程序部署到机器人上运行
- 声明支持 Claude Code、Codex、OpenClaw、Hermes 四种 agent 与四种机器人

## 适用场景

- 用自然语言 agent 控制桌面机器人说话、点头、看环境
- 没有机器人时用虚拟 lamp 学习机器人编程
- 为机器人编写并部署主动触发的物理技能（Physical Skills）

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L19: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears
> L108: **Programs** are the robot's apps, one job each: `pai-eyes` sees, `pai-voice` listens and speaks, `pai-body` moves

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20"]
    y-axis "stars" 613 --> 619
    line [614, 617, 618]
```

2026-12-17 614 → 2026-12-20 618（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `490927324160` · [字段定义](../../DATASET.md)*
