# stixez/droid-mcp

⭐ 75 · Kotlin · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/stixez/droid-mcp) · [官网](https://stixez.github.io/droid-mcp/) · 个人维护

**把安卓手机能力暴露为 MCP 工具供 AI 调用的应用与 SDK**

droid-mcp 提供一个 Android 应用和一个 Kotlin SDK，把日历、联系人、短信、文件、相机、通知、屏幕控制等 50+ 模块共 160+ 项能力封装为 MCP 工具。三种用法：安装应用后接入 Claude Code/Codex/Cursor 等客户端；SDK 内跑本地模型直接调用工具；SDK 在手机上起 HTTP 服务器供任意 MCP 客户端经 Wi-Fi 访问。写操作前在手机端弹出审批，记录每次调用，按客户端发放 token。运行需 Android 9+，不上架 Google Play。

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

- 160+ 工具、50+ 模块，每个模块仅申请自身权限
- 写/删/改操作在手机端弹窗审批，可按客户端发独立 token
- SDK 支持端上本地模型直接调用与 HTTP MCP 服务器两种模式
- guide_user 工具可在屏幕上指引位置并等待用户手动完成

## 适用场景

- 让 Claude Code 直接读写手机日历、发短信、操作屏幕
- 在 App 内集成端上模型并赋予其设备操作能力
- 通过 USB/局域网把手机作为 AI agent 的工具端

## 场景标签

 · 领域:移动端/AI 工具接入

## 证据(README 行号)

> L14: Three ways to use it:
> L20: There are 160+ tools in 50+ modules, each with only its own permissions. See all tools.
> L45: ## Use the SDK

## 星数曲线

```mermaid
xychart-beta
    title "stixez/droid-mcp 星数(近 18 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 39 --> 78
    line [42, 44, 45, 47, 50, 53, 56, 58, 64, 66, 67, 69, 70, 72, 73, 74, 75, 75]
```

2026-11-12 42 → 2026-12-11 75（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5ef94a13f82e` · [字段定义](../../DATASET.md)*
