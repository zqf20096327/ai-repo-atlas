# autonomous-ai/lampOS

⭐ 611 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/autonomous-ai/lampOS) · [官网](autonomous.ai/lamp) · 组织维护

**为台灯机器人开发感知、动作、灯光与对话程序的操作系统**

lampOS 是 Autonomous 台灯随附的操作系统与开发指南：台灯由 lamp-eyes/lamp-ears/lamp-voice/lamp-body/lamp-tasks 等程序组成，通过 topics 与 services 通信；开发者的 Python 程序经桥接接入，其他语言可直连 WebSocket/JSON。提供 lm CLI（查找、读传感器、控制动作灯光、部署程序）、无代码 Physical Skills 与分步教程。'Think fast' 调用台灯内置聊天模型，'Think slow' 交给 OpenClaw/Hermes 等 agent。部署需真实台灯或自带原生模拟器。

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

- 程序间以 topics/services 通信，Python 库外可经 WebSocket/JSON 桥接接入
- lm CLI 覆盖发现、传感器读取、动作灯光控制、日志与部署
- Physical Skills 用两个小文件定义，支持主动触发（如检测到用户到来）
- 内置原生模拟器 lm sim，无硬件也可运行程序（程序类功能）

## 适用场景

- 给台灯写程序让它点头、发光、说话
- 不用写代码定义技能，如说 'I did it!' 时庆祝
- 把程序部署到台灯上全天运行（如番茄钟伴侣）
- 用模拟器在没有硬件时开发调试程序

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L52: Your lamp is a set of programs: `lamp-eyes` sees, `lamp-ears` hears, `lamp-voice` talks,
> L71: - **Any language:** Python has the library; others talk to the bridge directly (WebSocket, JSON).
> L75: - **Think slow:** a task for the lamp's agent (OpenClaw or Hermes); by voice, also Claude Code, Codex or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/lampOS 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 565 --> 615
    line [569, 573, 576, 580, 579, 580, 584, 586, 590, 591, 592, 593, 594, 595, 597, 599, 602, 606, 609, 611, 611]
```

2026-11-15 569 → 2026-12-14 611（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `dfb1ceb67d5b` · [字段定义](../../DATASET.md)*
