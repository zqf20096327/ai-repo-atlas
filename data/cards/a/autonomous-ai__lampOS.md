# autonomous-ai/lampOS

⭐ 597 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/autonomous-ai/lampOS) · [官网](autonomous.ai/lamp) · 组织维护

**为 Autonomous 台灯编写感知、移动、发光与对话程序的 SDK 与 OS**

lampOS 是 Autonomous 台灯随附的操作系统，本仓库为开发者指南：通过 Python 库与 `lm` CLI 连接台灯，读写其 eyes/ears/voice/body/tasks 等程序发布的 topics 与 services；支持快速思考（台灯内置聊天模型）与慢思考（OpenClaw 或 Hermes 代理，语音时也可用 Claude Code、Codex、OpenCode）。提供 CLI、无代码 Physical Skills、Python 教程与完整示例程序四部分，并支持把技能或程序部署到台灯上独立运行；无实体灯时可用 `lm sim` 模拟器。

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

- Python 库 + `lm` CLI 访问台灯的 topics/services，其他语言可经 WebSocket/JSON 直连桥接
- 快思考用台灯内置聊天模型，慢思考走 OpenClaw/Hermes 代理
- 无代码 Physical Skills：动作、灯光与语音技能可推送到台灯自主触发
- `lm sim` 模拟器与 `lm mirror` 3D 预览，无需实体灯即可开发

## 适用场景

- 为自己的台灯编写感知房间、点头、发光的定制程序
- 用无代码 Physical Skills 做主动提醒（晚安、庆祝）
- 在浏览器里实时观察台灯状态并回放 topic 记录
- 把程序部署到台灯上脱离电脑长期运行

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L41: Your lamp is a set of programs: `lamp-eyes` sees, `lamp-ears` hears, `lamp-voice` talks,
> L64: - **Think slow:** a task for the lamp's agent (OpenClaw or Hermes); by voice, also Claude Code, Codex or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/lampOS 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 483 --> 607
    line [536, 493, 552, 554, 555, 559, 560, 567, 569, 573, 576, 580, 579, 580, 584, 586, 590, 591, 592, 593, 594, 595, 597]
```

2026-11-02 536 → 2026-12-05 597（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b6a49445c90a` · [字段定义](../../DATASET.md)*
