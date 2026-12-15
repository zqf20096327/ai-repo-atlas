# autonomous-ai/lampOS

⭐ 611 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/autonomous-ai/lampOS) · [官网](autonomous.ai/lamp) · 组织维护

**为 Autonomous 台灯机器人开发的操作系统与开发者指南**

lampOS 是 Autonomous 台灯随产品发布的操作系统，仓库内含开发者指南：台灯由多个程序组成（eyes 看视觉、ears 听声音、voice 说话、body 控制动作、tasks 运行代理），程序间通过 topics 与 services 通信。开发者可通过 Python 库或 WebSocket/JSON 桥接以任意语言编程，也能用 `lm` CLI 无代码操作，编写 Physical Skills（两个文件、无代码）并 `lm deploy` 到台灯独立运行；提供 3D 镜像模拟器供无台灯环境使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化程序架构：eyes/ears/voice/body/tasks 经 topics/services 通信
- 提供 CLI（`lm`）、Python 库与 WebSocket/JSON 桥接三种开发方式
- 无代码的 Physical Skills：文件式定义，支持事件触发（Proactive）
- 无台灯时可运行原生模拟器与 3D 镜像（`lm mirror`/`lm sim`）

## 适用场景

- 为台灯编写自定义动作、灯光与语音程序
- 构建感知触发型主动技能（如检测到人离开时调暗灯光）
- 部署常驻程序让台灯全天独立运行
- 在没有实体台灯时用模拟器开发与调试

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L52: Your lamp is a set of programs: `lamp-eyes` sees, `lamp-ears` hears, `lamp-voice` talks,
> L74: - **Think fast:** a quick line from the lamp's chat model, in its character.
> L94: Most agents' skills are digital. Your lamp's Physical Skills move, light up and speak in the room:

## 星数曲线

```mermaid
xychart-beta
    title "autonomous-ai/lampOS 星数(近 20 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 570 --> 614
    line [573, 576, 580, 579, 580, 584, 586, 590, 591, 592, 593, 594, 595, 597, 599, 602, 606, 609, 611, 611]
```

2026-11-16 573 → 2026-12-15 611（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `7d798ea18d28` · [字段定义](../../DATASET.md)*
