# autonomous-ai/physical-ai

⭐ 674 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/autonomous-ai/physical-ai) · [官网](https://autonomous.ai/lamp) · 组织维护

**给 AI 智能体连接机器人身体的机器人操作系统与 SDK**

PhysicalAI 是面向机器人开发的操作系统与 SDK：通过 pai CLI 管理机器人实例（含虚拟 lamp），以 topics/services/actions 三种通信方式组织 pai-eyes、pai-voice、pai-body 等内置程序，用户程序可与其并行运行。支持接入 Claude Code、Codex、OpenClaw、Hermes 等智能体，以及 Lamp、Intern、Reachy Mini、Unitree Go2-W 等机器人；提供 Python 与 JavaScript SDK、Physical Skill 部署、模拟器与浏览器查看器。Windows 用 pip 安装 SDK，macOS/Linux 用 shell 脚本装 CLI。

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

- 支持 Claude Code、Codex、OpenClaw、Hermes 等智能体接入，可自带
- 适配 Lamp、Intern、Reachy Mini、Unitree Go2-W 等机器人，并提供默认虚拟 lamp
- Python（3.10+）与 JavaScript（Node.js 22+）SDK，其他语言可经 WebSocket 接入
- pai CLI 支持技能/程序部署到机器人本体运行，无需笔记本

## 适用场景

- 在桌面机器人上运行语音、灯光、动作等交互程序
- 让现有 AI 智能体获得摄像头、麦克风与身体动作能力
- 无硬件时用模拟器开发和测试机器人程序

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **PhysicalAI** is the open-source operating system that brings them together. **Give any agent a body**: eyes, ears,
> L111: **Programs** are the robot's apps, one job each: `pai-eyes` sees, `pai-voice` listens and speaks, `pai-body` moves
> L131: Python, JavaScript or any language over WebSocket.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/physical-ai 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 608 --> 680
    line [614, 617, 618, 653, 669, 674]
```

2026-12-17 614 → 2026-12-23 674（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `904e6222ab00` · [字段定义](../../DATASET.md)*
