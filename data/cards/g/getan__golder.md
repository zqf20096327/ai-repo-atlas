# getan/golder

⭐ 33 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/getan/golder) · [官网](https://golder-cli.pages.dev) · 个人维护 · 中文 README

**开源 Go AI 编码 agent，覆盖桌面 GUI、Android 与终端/CLI**

以 Go 编写的开源 AI 编码 agent，提供原生桌面 GUI、Android 客户端与终端（TUI/REPL/headless CLI）三种形态，共享同一 Agent 运行时。可检查代码库、编辑文件、运行命令与测试、驱动浏览器；通过可配置的审批、凭据脱敏与 OS 沙箱（Linux 用 bubblewrap，macOS 用 sandbox-exec）控制敏感操作。桌面端经 Releases 安装包分发，CLI 为单二进制，可脚本或 Homebrew 安装；浏览器工具需已装 Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 桌面 GUI、Android 应用与终端 CLI 共享同一 Agent 运行时能力
- 可配置的审批、凭据脱敏与 OS 沙箱安全边界
- 终端工作区分屏并列 agent、shell 与浏览器，支持 detach 后台保持
- Android 客户端经 JNI 内嵌 Go Agent，含 Keystore 凭据与 APK 安装工具

## 适用场景

- 在终端分屏工作区里让 agent 编码，同时保留 shell 与浏览器
- 在 Android 手机上运行编码 agent 并管理项目会话
- 在 CI/脚本中以 headless CLI 形式调用 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Golder is an open-source AI coding agent in Go, available as a native desktop app, an Android app and a terminal/CL
> L15: Choose the interface that fits your work: **Golder GUI** for a graphical project and session workspace; **Golder An

## 星数曲线

```mermaid
xychart-beta
    title "getan/golder 星数(近 11 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-26", "2026-12-04", "2026-12-10", "2026-12-12"]
    y-axis "stars" 19 --> 34
    line [20, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33]
```

2026-11-13 20 → 2026-12-12 33（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2a3d32bcf3c5` · [字段定义](../../DATASET.md)*
