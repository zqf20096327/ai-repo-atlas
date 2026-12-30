# stixez/droid-mcp

⭐ 93 · Kotlin · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/stixez/droid-mcp) · [官网](https://stixez.github.io/droid-mcp/) · 个人维护 · 中文 README

**让 AI 通过 MCP 操作 Android 手机：170+ 工具的应用与 SDK**

由一个 Android 应用和一个 Kotlin SDK 组成，将日历、联系人、短信、文件、相机、通知、屏幕控制等 50+ 模块封装为 170+ 个 MCP 工具，供 Claude Code、Codex、Cursor 等客户端或设备端本地模型调用。应用通过 Wi-Fi/USB/Tailscale 暴露 HTTP MCP 服务，带 bearer token、Origin 校验、HTTPS、按客户端的 token 与工具集划分；写入类操作在手机上弹审批确认，并记录调用日志（CSV 导出）。未上架 Google Play，通过 GitHub 检查更新。Apache 2.0 许可。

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

- 170+ 个 MCP 工具，按模块划分权限，app 端逐项授权
- 写入/删除/发送类操作在手机端弹审批（单次/一小时/总是）
- 三种使用方式：应用直连、SDK 内嵌本地模型、SDK 起 MCP 服务器
- 支持 HTTPS、只读模式、按网络/时段自动暂停、四语言界面

## 适用场景

- 用 Claude Code 在电脑上读取和操作手机的日历、短信、文件
- 在自己开发的 Android 应用内嵌本地模型并调用设备工具
- 通过无障碍服务让 agent 指点屏幕位置引导用户完成操作
- 给每台电脑分配独立 token 与受限工具集做权限隔离

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  An app and an SDK that turn calendar, contacts, SMS, files, camera, notifications, screen control and more
> L5:  into MCP tools for Claude, Codex, Cursor or an on-device model.
> L18: - **SDK, MCP server:** your app runs an HTTP server on the phone that any MCP client can reach over Wi-Fi.

## 星数曲线

```mermaid
xychart-beta
    title "stixez/droid-mcp 星数(近 17 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 65 --> 95
    line [67, 69, 70, 72, 73, 74, 75, 76, 78, 79, 80, 83, 84, 85, 87, 89, 93]
```

2026-12-01 67 → 2026-12-30 93（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `5574d6ecb399` · [字段定义](../../DATASET.md)*
