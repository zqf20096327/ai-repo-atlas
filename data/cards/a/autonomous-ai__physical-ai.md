# autonomous-ai/physical-ai

⭐ 617 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给 AI agent 加上感知、语音与机器人身体的物理 AI SDK/OS**

面向物理 AI agent 的开源操作系统与 Python SDK（physical-ai-sdk），通过 `pai` CLI 发现局域网内机器人、读取传感器（topics）、调用服务（services）与动作（actions），并支持将 Physical Skill 或 Python 程序推送到机器人本体运行。兼容 Claude Code、Codex、OpenClaw、Hermes 等 coding agent 作为机器人的控制端，支持 Lamp、Intern、Reachy Mini、Unitree Go2-W 等机器人，并内置本地模拟器 `pai sim` 供无硬件时使用。需 Python 3.10+ 虚拟环境，注意有同名 `pai` 包需隔离安装。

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

- 通过 topics/services/actions 三种通信原语读写机器人传感器与执行器
- 内置本地模拟器 `pai sim` 与浏览器 3D 镜像，无硬件可运行
- 支持无代码 Physical Skills 与 Python 程序推送到机器人部署（`pai deploy`）
- 兼容 Claude Code、Codex、OpenClaw、Hermes 作为机器人的 agent，也支持 WebSocket+JSON 直接对接

## 适用场景

- 为桌面机器人（如 Reachy Mini、台灯）编写感知与动作程序
- 无硬件时用模拟器学习机器人开发流程
- 让 coding agent 通过语音或任务指令控制机器人的身体
- 把 Python 程序部署到机器人上脱离笔记本独立运行

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **The "Android" for physical AI agents.** Give Hermes, Claude Code, Codex and other AI agents eyes, ears, a voice an
> L23: Use `pai` to discover your robot, read its sensors and call its services.
> L106: - Give longer tasks to the robot’s agent (OpenClaw or Hermes). By voice, you can also use Claude Code, Codex or Op


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `1ae69e707b7f` · [字段定义](../../DATASET.md)*
