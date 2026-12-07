# autonomous-ai/lampOS

⭐ 602 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/autonomous-ai/lampOS) · [官网](autonomous.ai/lamp) · 组织维护

**给 Autonomous 台灯编程的开源 OS：感知、移动、发光、对话**

lampOS 是 Autonomous 台灯随附的操作系统，将灯体拆为多个程序：lamp-eyes 视觉、lamp-ears 听觉、lamp-voice 语音、lamp-body 运动、lamp-tasks 思考，程序间通过 topics/services 通信。开发者从笔记本经 Wi-Fi 以 Python 库或 WebSocket/JSON 桥接任意语言编程，可用 lm CLI 无代码操作，支持模拟器（lm sim）、3D 镜像、Physical Skills 与程序部署到灯上独立运行。快思考走灯内聊天模型，慢思考交给灯上的 agent（OpenClaw 或 Hermes），语音场景也可用 Claude Code、Codex、OpenCode。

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

- topics/services 消息架构连接视觉、听觉、语音、运动与思考程序
- lm CLI 无代码操作：发现设备、读取传感、发布消息、部署程序
- Physical Skills 以两个小文件定义动作、发光与语音，无需代码
- lm sim 模拟器与 lm mirror 3D 镜像支持无硬件开发

## 适用场景

- 为自己的台灯写 Python 程序控制动作、灯光与语音
- 用模拟器在没有硬件时开发与调试
- 部署程序到台灯上全天独立运行（如番茄钟助手）
- 定义触发式 Physical Skill，如进门问候或深夜自动休眠

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L41: Your lamp is a set of programs: `lamp-eyes` sees, `lamp-ears` hears, `lamp-voice` talks,
> L64: - **Think slow:** a task for the lamp's agent (OpenClaw or Hermes); by voice, also Claude Code, Codex or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/lampOS 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 483 --> 612
    line [493, 552, 554, 555, 559, 560, 567, 569, 573, 576, 580, 579, 580, 584, 586, 590, 591, 592, 593, 594, 595, 597, 599, 602]
```

2026-11-07 493 → 2026-12-07 602（+109）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `17eb18e2b2b1` · [字段定义](../../DATASET.md)*
