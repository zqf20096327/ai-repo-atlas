# stixez/droid-mcp

⭐ 93 · Kotlin · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/stixez/droid-mcp) · [官网](https://stixez.github.io/droid-mcp/) · 个人维护

**把 Android 手机功能变成 180+ MCP 工具供 AI 调用**

提供 Android 应用与 Kotlin SDK 两种形态，将日历、联系人、短信、文件、相机、通知、屏幕控制等功能封装为 50+ 模块共 180+ 个 MCP 工具，供 Claude Code、Codex 或任意 MCP 客户端、端上模型调用。应用侧支持危险操作审批通知、按客户端分配 token 与工具集、调用日志 CSV 导出、HTTPS/TLS、只读模式，并支持 Wi-Fi、USB adb 转发与 Tailscale 连接。不在 Google Play 上架，通过 GitHub 检查更新。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 180+ MCP 工具覆盖 50+ 模块，各模块权限独立
- 三种使用方式：现成应用、端上本地模型直调、手机上跑 MCP HTTP 服务器
- 危险操作需在手机上点击审批，可按时长/客户端粒度设置
- 支持 HTTPS、按客户端 token、只读模式与调用日志导出

## 适用场景

- 让 Claude Code 代为读日历、发短信、传文件
- 在自己的 Android 应用里接入端上模型调用手机功能
- 通过 Wi-Fi/USB 将手机作为 MCP 服务器提供给桌面 AI 客户端

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  An app and an SDK that turn calendar, contacts, SMS, files, camera, notifications, screen control and more
> L5:  into MCP tools for Claude Code, Codex, any other MCP client or an on-device model.
> L20: There are 180+ tools in 50+ modules, each with only its own permissions. See all tools.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6649bffc8f60` · [字段定义](../../DATASET.md)*
