# jfarcand/mirroir-mcp

⭐ 481 · Swift · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 MCP agent 通过 iPhone Mirroring 操控真实 iPhone 的 MCP 服务器**

基于 macOS iPhone Mirroring 的 MCP 服务器：agent 通过 45 个工具（点击、输入、滑动、读屏、监听）操作真实 iPhone，无需在手机上安装任何东西。探索过程可固化为 SKILL.md 技能，技能可编译为不含模型的回放测试用于 CI 并给出 DRIFT 判定；默认本地 OCR 读屏，也可用 agent 的视觉模型。默认只暴露 14 个只读工具，支持 blockedApps、kill switch、无遥测。需 macOS 15+ 与 iPhone Mirroring。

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

- 45 个 MCP 工具驱动真实 iPhone 的点击/输入/滑动/读屏
- 技能编译为无模型回放，可在 CI 中检测 DRIFT
- 默认只读工具集 + blockedApps + kill switch 的权限模型
- 标准 VNC 协议输出，浏览器/VNC 客户端亦可接入

## 适用场景

- 让 Claude/Cursor 等 agent 帮我在 iPhone 上发消息、建日程、整理邮件
- 把一次性的手机操作固化成可回放的自动化测试
- 跨 iPhone、浏览器和 HTTP 跑同一场景并核对漂移

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L69: - **Tools.** 45 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.
> L62:    explore ──▶ SKILL.md ──▶ compile ──▶ replay, no LLM ──▶ CI: pass · fail · DRIFT

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 266 --> 495
    line [285, 289, 291, 296, 297, 298, 333, 362, 376, 385, 394, 398, 403, 414, 424, 425, 430, 435, 440, 449, 455, 460, 464, 471, 476, 476]
```

2026-11-08 285 → 2026-12-08 476（+191）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `48c5b5864b6a` · [字段定义](../../DATASET.md)*
