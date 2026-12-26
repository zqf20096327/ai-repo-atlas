# stixez/droid-mcp

⭐ 87 · Kotlin · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/stixez/droid-mcp) · [官网](https://stixez.github.io/droid-mcp/) · 个人维护

**Android 应用+SDK：把手机功能变成 170+ 个 MCP 工具供 AI 调用**

提供两种形态：可直接安装的 Android 应用与 Kotlin SDK（经 JitPack 分发）。应用将日历、联系人、短信、文件、相机、通知、屏幕控制等 50+ 模块封装为 170+ 个 MCP 工具，供 Claude Code、Codex、Cursor 或端侧本地模型通过 Wi-Fi/USB/Tailscale 调用。关键机制包括：每次增删改操作前在手机端弹出审批通知、按电脑分配独立 token 与工具集、全部调用留痕并支持 CSV 导出。分发不在 Google Play（政策不允许辅助功能+短信的 AI 控制），仅通过 GitHub Release 提供 APK，要求 Android 9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 170+ 个 MCP 工具覆盖 50+ 模块，每模块只申请自身权限
- 手机端审批机制：发送/删除/修改前需用户确认，可按时长与电脑细分
- SDK 支持端侧模型直接调用与 HTTP MCP 服务器两种接入方式
- 支持 HTTPS/mDNS、密码保护备份迁移，界面含简体中文等 4 种语言

## 适用场景

- 让 Claude Code 查询日历、发短信、操作手机上的应用
- 在自己的 Android 应用里嵌入端侧模型并通过 SDK 调用手机能力
- 电脑上的 AI 客户端通过 Wi-Fi 或 USB 远程控制手机
- 限制 AI 只能调用部分工具并记录所有调用日志

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  An app and an SDK that turn calendar, contacts, SMS, files, camera, notifications, screen control and more
> L14: Three ways to use it:
> L20: There are 170+ tools in 50+ modules, each with only its own permissions. See all tools.

## 星数曲线

```mermaid
xychart-beta
    title "stixez/droid-mcp 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 64 --> 89
    line [66, 67, 69, 70, 72, 73, 74, 75, 76, 78, 79, 80, 83, 84, 85, 87, 87]
```

2026-11-27 66 → 2026-12-26 87（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d4e2fe5fd4e8` · [字段定义](../../DATASET.md)*
