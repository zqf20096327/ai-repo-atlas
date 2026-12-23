# heikeyangle-code/pi-android

⭐ 50 · Kotlin · MIT · 推送 2026-12-22 · [GitHub](https://github.com/heikeyangle-code/pi-android) · 个人维护 · 中文 README

**在 Android 上原生运行 Pi 编码 Agent 的第三方客户端**

基于官方 Pi Coding Agent SDK（@earendil-works/pi-coding-agent 1.10.0）的第三方 Android 原生前端，MIT 许可。内置 Ubuntu 24.04 容器（TAWCROOT/PRoot/Proroot/Chroot 四种引擎）与可选原生 Termux 双 Linux 环境，通过薄 Node.js sdk-host 调用官方 SDK，桌面端 ~/.pi 配置、扩展、技能、MCP 服务器直接可用。提供 120Hz Compose 界面、词级 diff、多标签 PTY 终端、/tree 会话分支与 80 列虚拟 TUI。会话数据全部本地存储，无遥测；不上架 Google Play，需侧载 APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接运行官方 Pi 1.10.0 SDK，~/.pi 扩展/技能/MCP 与桌面端兼容
- Ubuntu 24.04 容器（4 种引擎）+ 可选原生 Termux 双 Linux 运行时
- OAuth / API key / 自定义中转接入模型，会话本地 JSONL 存储并支持 /tree 分支
- 词级内联 diff、多标签 PTY 终端与 80 列移动虚拟 TUI

## 适用场景

- 在手机上运行编码 Agent 读写项目文件、应用编辑并跑测试
- 复用桌面端已有的 Pi 扩展、技能与 MCP 服务器配置
- 本地管理 Ubuntu/Termux 两套 Linux 开发环境
- 按 OAuth 订阅账号或自定义中转端点连接自己的模型

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A native Android AI coding agent built directly on the official Pi SDK — Dual-System Linux (Ubuntu 24.04 + Native T
> L31: - **Official Pi 1.10.0 Core, 100% Desktop Parity**: Runs `@earendil-works/pi-coding-agent` directly over a typed JS
> L107: Pi for Android is a third-party native Android client built directly on top of the official upstream Pi Coding Age

## 星数曲线

```mermaid
xychart-beta
    title "heikeyangle-code/pi-android 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 20 --> 52
    line [22, 24, 25, 26, 30, 31, 32, 34, 37, 38, 40, 41, 40, 43, 45, 47, 48, 50, 50]
```

2026-11-24 22 → 2026-12-23 50（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `47ad0b9365a6` · [字段定义](../../DATASET.md)*
