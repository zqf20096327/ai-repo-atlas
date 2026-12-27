# autonomous-ai/physical-ai

⭐ 680 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给机器人装上 AI agent 的开源机器人操作系统（SDK+CLI）**

PhysicalAI 定位为 agentic robotics 的开源操作系统：把 Claude Code、Codex、OpenClaw 等 agent 连接到虚拟或真实机器人（Lamp、Intern、Reachy Mini、Unitree Go2-W）。核心机制包括 pai CLI 与 Python/JavaScript SDK、topics/services 通信模型、两个文件定义的 Physical Skill（支持主动触发）、以及可部署到机器人本体的程序运行。无需硬件即可在浏览器环境 FILAMENT 中使用虚拟机器人，真实机器人通过局域网 Wi-Fi 连接。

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

- pip 安装 SDK，无需机器人即可用虚拟 Lamp/Reachy Mini 开发
- topics/services 两种进程间通信：pai-eyes/pai-voice/pai-body 分工运行
- 两个小文件定义 Physical Skill，支持感知触发的主动技能
- Python/JavaScript SDK 及任意语言经 WebSocket 接入，程序可部署到机器人本体

## 适用场景

- 没有真机时在虚拟环境里开发机器人程序
- 让编码 agent（如 Claude Code）帮自己改进机器人行为
- 给桌面小机器人编写技能并部署到设备上长期运行

## 场景标签

`编码 Agent` `语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears,
> L112: |**Robot**|A body: a real one on your network, or a virtual one on your computer.|`pai robot`|
> L117: On the robot, programs each do one job: `pai-eyes` sees, `pai-voice` listens and speaks, `pai-body` moves. Yours r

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `ff546d6d8fd3` · [字段定义](../../DATASET.md)*
