# stixez/droid-mcp

⭐ 73 · Kotlin · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/stixez/droid-mcp) · [官网](https://stixez.github.io/droid-mcp/) · 个人维护

**让 AI 操控 Android 手机的 MCP 工具应用与 SDK（160+ 工具）**

提供 Android 应用与 Kotlin SDK 两种形态，把日历、联系人、短信、文件、相机、通知、屏幕控制等封装为 160+ 个 MCP 工具（50+ 模块，各模块仅含自身权限），供 Claude Code、Codex、Cursor 等客户端或端上本地模型调用。三种用法：直接装应用连接桌面客户端；SDK 内嵌本地模型直接调用工具；SDK 在手机上起 HTTP 服务器供任意 MCP 客户端经 Wi-Fi/USB 访问。写入类操作需手机端批准，支持每台电脑独立 token、调用日志、TLS、只读模式。未上架 Google Play，运行需 Android 9+。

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

- 160+ MCP 工具覆盖 50+ 模块（日历、短信、文件、相机、屏幕控制等）
- 写入/删除/发送操作需手机端通知批准，并记录每次调用
- SDK 支持端上本地模型直接调用与 HTTP 服务器两种集成方式
- guide_user 工具可指引手动操作步骤并等待完成

## 适用场景

- 在 Claude Code 中让 AI 代为查日历、发短信、控制手机
- 自己的 Android 应用内嵌本地模型直接调用设备能力
- 通过 MCP 服务器让任意 MCP 客户端经 Wi-Fi/USB 访问手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L4:  An app and an SDK that turn calendar, contacts, SMS, files, camera, notifications, screen control and more
> L5:  into MCP tools for Claude, Codex, Cursor or an on-device model.
> L20: There are 160+ tools in 50+ modules, each with only its own permissions. See all tools.

## 星数曲线

```mermaid
xychart-beta
    title "stixez/droid-mcp 星数(近 17 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 37 --> 76
    line [40, 42, 44, 45, 47, 50, 53, 56, 58, 64, 66, 67, 69, 70, 72, 73, 73]
```

2026-11-07 40 → 2026-12-07 73（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ae18598d2494` · [字段定义](../../DATASET.md)*
