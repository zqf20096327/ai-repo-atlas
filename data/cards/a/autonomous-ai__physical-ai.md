# autonomous-ai/physical-ai

⭐ 680 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给 AI agent 赋身体、给机器人赋智能的开源机器人操作系统**

面向机器人开发者的开源系统：以 Python SDK（pip install physical-ai-sdk）与 JavaScript 包形式提供 CLI（pai）和库，将摄像头、麦克风、触觉、电机等硬件抽象为 topic/service 消息层，让 Claude Code、Codex、OpenClaw、Hermes 等 agent 可驱动物理或虚拟机器人（Lamp、Intern、Reachy Mini、Unitree Go2-W）。架构分感知、知识、三层大脑（反射/快思考/慢思考）、动作五层；开发者可写程序、技能、环境，或移植新 agent 与新机器人。程序可部署到机器人上脱离笔记本独立运行。限制：无真实机器人时部分功能（如运行技能）不可用，虚拟机器人先用于开发。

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

- topic/service 消息架构，单个程序崩溃不影响其余功能
- 三层大脑：免网络的即时反射、快模型对话、慢 agent 长任务
- 提供虚拟机器人（Lamp 模拟器），无需硬件即可开发
- pai CLI 支持程序部署、日志、环境创建与提交

## 适用场景

- 给桌面机器人编写感知触发的反射程序
- 为 agent 接入物理机器人的语音、视觉与运动能力
- 创建机器人行为测试环境并发布给他人挑战
- 参加物理 AI 黑客松，在模拟环境中调试机器人程序

## 场景标签

 · 领域:机器人/具身智能开发平台

## 证据(README 行号)

> L9: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears,
> L62: Each layer is made of small programs with one job each. If the one that sees crashes, the robot can still hear you.
> L80: pip install physical-ai-sdk

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 9 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 608 --> 686
    line [614, 617, 618, 653, 669, 674, 675, 677, 680]
```

2026-12-17 614 → 2026-12-27 680（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `653c55640a0e` · [字段定义](../../DATASET.md)*
