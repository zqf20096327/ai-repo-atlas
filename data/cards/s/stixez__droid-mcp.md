# stixez/droid-mcp

⭐ 80 · Kotlin · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/stixez/droid-mcp) · [官网](https://stixez.github.io/droid-mcp/) · 个人维护

**让 AI 操作 Android 手机的应用与 SDK，含 160+ MCP 工具**

将手机的日历、联系人、短信、文件、相机、通知、屏幕控制等封装为 160+ MCP 工具（50+ 模块，各自仅需自身权限），供 Claude Code、Codex、Cursor 或端上本地模型调用。提供三种使用方式：直接安装应用连接桌面客户端（无需代码）、SDK 内嵌本地模型调用工具、SDK 在手机上运行 HTTP 服务器供任意 MCP 客户端经 Wi-Fi 访问。敏感操作（发送/删除/修改）前在手机上弹出审批，支持逐计算机 token 与工具集、调用日志 CSV 导出、HTTPS、只读模式，未上架 Google Play（政策限制），经 GitHub 发布 APK 或 JitPack 集成 SDK。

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

- 160+ MCP 工具、50+ 模块，每模块仅要求自身权限
- 写操作前手机端审批（单次/一小时/永久、可按计算机区分）
- SDK 支持端上本地模型直接调用与 HTTP 服务器两种接入方式
- 支持 HTTPS/TLS、只读模式、调用日志与 CSV 导出

## 适用场景

- 让 Claude Code / Cursor 等客户端读写手机上的日历、短信、文件
- 在 Android 应用内嵌本地模型直接调用设备能力
- 通过无障碍服务让 agent 引导用户完成屏幕上的操作步骤

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Let an AI use your Android phone.
> L5:  into MCP tools for Claude, Codex, Cursor or an on-device model.
> L20: There are 160+ tools in 50+ modules, each with only its own permissions. See all tools.

## 星数曲线

```mermaid
xychart-beta
    title "stixez/droid-mcp 星数(近 17 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 47 --> 83
    line [50, 53, 56, 58, 64, 66, 67, 69, 70, 72, 73, 74, 75, 76, 78, 79, 80]
```

2026-11-20 50 → 2026-12-19 80（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `559b2b35068d` · [字段定义](../../DATASET.md)*
