# autonomous-ai/physical-ai

⭐ 693 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给机器人与 AI agent 提供连接的开源机器人操作系统**

PhysicalAI 定位为 agentic robotics 的开源操作系统，通过五层架构（感官/知识/大脑/行动/机器人）让 AI agent 获得物理身体、让机器人获得推理能力。核心机制包括：基于 topic/service 的消息通信、三速大脑（无需联网的反射、快速模型对话、Claude Code/Codex 等 agent 处理长任务）、文本文件定义的 Skills。提供 Python 3.10-3.13 的 SDK 与 JavaScript/WebSocket 接口，支持虚拟机器人开发，程序可部署到真实机器人独立运行。面向想要为机器人编写行为的开发者，当前配套线上 hackathon（FILAMENT 等四个虚拟房间）与实体机器人 Lamp。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- topic/service 消息机制连接各层小程序，单组件崩溃不影响其他功能
- 三速大脑架构：本地反射、快速模型、慢速 agent 长任务
- 支持 Claude Code、Codex、OpenClaw、Hermes 四种 agent 接入
- 提供虚拟机器人（Lamp 模拟器）无需实体硬件即可开发

## 适用场景

- 用 Python/JS 编写机器人反射行为程序
- 在虚拟环境中训练并提交机器人挑战程序
- 将开发好的程序部署到实体机器人独立运行

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears,
> L52: - **Slow thinking** takes minutes. An agent, such as Claude Code or Codex, does a longer task and reports back.
> L62: Each layer is made of small programs with one job each. If the one that sees crashes, the robot can still hear you.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 11 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 607 --> 700
    line [614, 617, 618, 653, 669, 674, 675, 677, 680, 683, 693]
```

2026-12-17 614 → 2026-12-30 693（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e0ba7151a60a` · [字段定义](../../DATASET.md)*
