# jfarcand/mirroir-mcp

⭐ 460 · Swift · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/jfarcand/mirroir-mcp) · [官网](https://mirroir.dev) · 个人维护

**让 MCP agent 通过 iPhone Mirroring 操作真实 iPhone 的服务器**

基于 macOS iPhone Mirroring 的 MCP 服务器：45 个工具（点击、输入、滑动、读屏、监听）让 Claude、Codex、Cursor 等 MCP 客户端操作手机上已登录的应用，手机端无需安装任何东西。探索过的操作可固化为 SKILL.md 技能，编译为不依赖模型的回放用于 CI，并给出 DRIFT 判定。默认只读、本地 OCR 读屏、无遥测，提供权限文件、应用黑名单与暂停开关。需要 macOS 15+ 与已连接的 iPhone。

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

- 45 个 MCP 工具驱动点击/输入/滑动/读屏/监听，手机端零安装
- 探索生成 SKILL.md 技能，编译为无 AI 参与的回放并可入 CI
- 默认仅暴露 14 个只读工具，支持 blockedApps 与 mirroir pause 急停
- 支持 VNC、浏览器页面等跨设备控制手机

## 适用场景

- 让 agent 在 Spotify 上与我对话并生成播放列表
- 自动读取日程、回复邮件、整理 WhatsApp 消息
- 在真实 iPhone 上测试 App 登录界面并纳入 CI
- 跨 iPhone、浏览器与 HTTP 跑同一场景并检查漂移

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Claude, Codex, Cursor or any MCP agent taps, types, swipes and reads your iPhone through macOS iPhone Mirroring, wi
> L55: - **Tools.** 45 MCP tools: tap, type, swipe, read the screen, listen, and `run_steps` for a sequence in one call.

## 星数曲线

```mermaid
xychart-beta
    title "jfarcand/mirroir-mcp 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 248 --> 479
    line [272, 273, 267, 285, 289, 291, 296, 297, 298, 333, 362, 376, 385, 394, 398, 403, 414, 424, 425, 430, 435, 440, 449, 455, 460]
```

2026-11-01 272 → 2026-12-04 460（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c4dee249e8f5` · [字段定义](../../DATASET.md)*
