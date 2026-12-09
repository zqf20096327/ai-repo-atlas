# autonomous-ai/lampOS

⭐ 602 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/autonomous-ai/lampOS) · [官网](autonomous.ai/lamp) · 组织维护

**为 Autonomous 台灯机器人提供感知、动作、灯光与 AI 交互的开发套件**

lampOS 是 Autonomous 台灯随附的操作系统与其开发指南：台灯由一组程序组成（lamp-eyes 看视觉、lamp-ears 听声音、lamp-voice 说话、lamp-body 做动作、lamp-tasks 做规划），程序之间通过 topics 与 services 两种方式通信。开发者可用 Python 库或经 WebSocket/JSON 桥接以任意语言为台灯编程，`lm` CLI 提供无代码路径；提供模拟器 `lm sim` 与浏览器 3D 镜像 `lm mirror`，支持把技能或程序部署到台灯本体独立运行。台灯的 AI 部分分快慢两层：内置聊天模型生成短句，慢任务交给 OpenClaw/Hermes 代理，也可经语音走 Claude Code、Codex 或 OpenCode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- topics/services 消息机制连接台灯的感官、动作、语音与规划程序
- `lm` CLI 无代码路径与 Python 库两条开发路线，其他语言可经 WebSocket/JSON 桥接
- 内置模拟器 `lm sim` 与浏览器 3D 镜像，无实体台灯也可运行部分内容
- 快慢两层 AI：聊天模型短句 + OpenClaw/Hermes 代理慢任务

## 适用场景

- 为台灯编写动作、灯光与语音互动程序并部署到台灯本体运行
- 用无代码 Physical Skills 让台灯主动响应你的到来等事件
- 在没有实体台灯时用模拟器体验和调试程序

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L52: Your lamp is a set of programs: `lamp-eyes` sees, `lamp-ears` hears, `lamp-voice` talks,
> L74: - **Think fast:** a quick line from the lamp's chat model, in its character.
> L75: - **Think slow:** a task for the lamp's agent (OpenClaw or Hermes); by voice, also Claude Code, Codex or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/lampOS 星数(近 23 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09"]
    y-axis "stars" 550 --> 606
    line [554, 555, 559, 560, 567, 569, 573, 576, 580, 579, 580, 584, 586, 590, 591, 592, 593, 594, 595, 597, 599, 602, 602]
```

2026-11-10 554 → 2026-12-09 602（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4fd4b7b9cd4d` · [字段定义](../../DATASET.md)*
