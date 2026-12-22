# autonomous-ai/physical-ai

⭐ 669 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给 AI agent 提供机器人身体的开源机器人操作系统**

PhysicalAI 定位为 agentic robotics 的开源操作系统：为支持的 agent（Claude Code、Codex、OpenClaw、Hermes）接入机器人本体（Lamp、Intern、Reachy Mini、Unitree Go2-W），提供视觉、语音、动作等程序（pai-eyes/pai-voice/pai-body），通过 topics/services/actions 三种通信方式与用户程序协作。提供 pai CLI、Python/JavaScript SDK、浏览器仿真器（无硬件可运行虚拟 lamp），支持将程序部署到机器人本机运行。安装要求 Python 3.10+ 或 Node.js 22+。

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

- 支持 4 种 agent 与 4 款机器人，含虚拟仿真器
- Python 与 JavaScript SDK 及 WebSocket 接入
- topics/services/actions 三种程序间通信方式
- pai CLI 支持 skill push 与程序部署到机器人

## 适用场景

- 无硬件时用浏览器仿真器开发机器人程序
- 给桌面机器人编写语音与动作交互应用
- 将程序部署到机器人上独立运行

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears,
> L15:  Claude Code
> L98: **Programs** are the robot's apps, one job each: `pai-eyes` sees, `pai-voice` listens and speaks, `pai-body` moves.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 5 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 609 --> 674
    line [614, 617, 618, 653, 669]
```

2026-12-17 614 → 2026-12-22 669（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0575a51c0e20` · [字段定义](../../DATASET.md)*
