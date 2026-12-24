# getan/golder

⭐ 149 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/getan/golder) · [官网](https://golder-cli.pages.dev) · 个人维护 · 中文 README

**面向开发者的 Go 语言开源 AI 编码 Agent，含桌面 GUI 与终端工作区**

用 Go 实现的 AI 编码 Agent，提供三种形态：原生桌面 GUI、终端 `golder workspace`（Agent + shell + 浏览器同屏分栏、按命名会话运行独立 daemon）、以及通过 JNI 共享同一 Go Agent 的原生 Android 应用。内置文件编辑、shell、会话、审批门控、OS 沙箱与凭据脱敏；会话内 `/swarm` 可委托独立子任务给多个 worker 并共享项目树。扩展侧提供 MCP 助手（飞书/Lark、docx）与第三方 golder-extras 应用生态。安装需 Ghostty 终端配合快速上手流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生桌面 GUI：项目/会话导航、流式对话、diff 卡片、审批与浏览器面板
- 终端工作区同屏运行 Agent、shell 与浏览器，命名会话各自 daemon
- 会话内 Swarm 多 worker 委派与审批式 review
- Kotlin/Compose Android 原生应用经 JNI 进程内运行同一 Go Agent

## 适用场景

- 在终端工作区里让 Agent 改代码并同屏查看 shell 与浏览器
- 用 /swarm 把独立子任务分派给多个 worker 并逐一审查改动
- 在 Android 手机上运行 Agent 管理项目、构建并安装 APK
- 通过 golder-extras 在工作区内使用 Bilibili/网易云/飞书等应用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Golder is an open-source AI coding agent in Go. This page focuses on what other coding agents do not ship together:
> L123: - **Terminal workspace with agent, shell and browser in one panel.** `golder workspace` keeps the agent, a shell a
> L122: - **Native Android app.** Kotlin/Compose runs the shared Go Agent in-process over JNI. Projects, file and Git tool

## 星数曲线

```mermaid
xychart-beta
    title "getan/golder 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 159
    line [29, 30, 31, 32, 33, 34, 35, 141, 146, 148]
```

2026-11-25 29 → 2026-12-24 148（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `c69382596545` · [字段定义](../../DATASET.md)*
