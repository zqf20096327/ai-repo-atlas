# autonomous-ai/lampOS

⭐ 606 · Rust · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/autonomous-ai/lampOS) · [官网](autonomous.ai/lamp) · 组织维护

**给桌面小台灯机器人的开发者 SDK 与操作系统，让灯能感知、说话、行动**

面向个人台灯机器人 lampOS 的开发工具包：灯作为 Wi-Fi 上的小型机器人，通过 topics/services 通信，由 lamp-eyes、lamp-ears、lamp-voice、lamp-body、lamp-tasks 等程序组成。提供 lm CLI（无代码操作）、Physical Skill 文本文件、Python/JavaScript 库、ROS 2 接口与模拟器 lm sim。可通过 MCP 把灯接入 Claude Code、Cursor 等 agent 客户端；灯内置聊天模型与 agent（OpenClaw 或 Hermes）执行 fast/slow 思考。安装用 curl 脚本、pip wheel 或源码克隆；需 Python 3.10+，JS 需 Node 22。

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

- topics/services 通信架构，支持 WebSocket/JSON 直连任意语言
- lm CLI 无代码控制：读取感知、说话、移动、灯光、fast/slow 思考
- 通过 MCP 协议接入 Claude Code/Cursor 等 agent 客户端
- 提供 lm sim 模拟器，无灯也可开发（Part 2 除外）

## 适用场景

- 给我的台灯机器人写技能：语音互动、灯光反馈、定时提醒
- 不买硬件，用 lm sim 在模拟器上先开发调试
- 用 Claude Code 之类 agent 通过 MCP 控制灯的动作和语音
- 用 Python 读取摄像头/麦克风话题做自定义程序

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L114: claude mcp add lamp -- lm mcp --lamp "$LAMP" --allow-actions
> L229: Your lamp is a set of programs: `lamp-eyes` sees, `lamp-ears` hears, `lamp-voice` talks,
> L252: - **Think slow:** a task for the lamp's agent (OpenClaw or Hermes); by voice, also Claude Code, Codex or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/lampOS 星数(近 22 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 555 --> 610
    line [559, 560, 567, 569, 573, 576, 580, 579, 580, 584, 586, 590, 591, 592, 593, 594, 595, 597, 599, 602, 606, 606]
```

2026-11-12 559 → 2026-12-11 606（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `ad0d0b7d3d1f` · [字段定义](../../DATASET.md)*
