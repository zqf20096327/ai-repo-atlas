# ferrumclaudepilgrim/claude-code-android

⭐ 418 · Shell · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ferrumclaudepilgrim/claude-code-android) · [官网](https://ferrumclaudepilgrim.com) · 个人维护

**在 Android 手机上原生运行 Claude Code CLI 的安装与管理方案**

提供一套脚本，在无 root、无桌面、无 SSH 的前提下于 Android 手机（Android 8+、64 位）运行 Anthropic 的 Claude Code CLI。给出三条路径：Termux 兼容层原生运行、proot-distro Ubuntu 内安装（约 2 GB 存储）、AVF 内置 Debian 虚拟机（实验性）。自带每日版本检查、崩溃检测回滚与旧版迁移脚本，并附设备兼容清单与安全章节。为独立社区项目，与 Anthropic 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装脚本（curl + bash install.sh）与 claude 启动器
- 每日自动检查新版，含启动崩溃检测、备份回滚与迁移脚本
- 三条安装路径：Termux 原生、proot Ubuntu、AVF Debian VM
- 为 Termux 编写麦克风输入模块并贡献上游 PR

## 适用场景

- 在手机上直接使用 Claude Code CLI 进行编码
- 通过 Termux:API/ADB 将 agent 接入通知、语音、地理围栏等 Android 能力
- 无电脑时在设备上编译 C/C++ 代码
- Android 8/10 老机型上运行当前版本 Claude Code

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  Native, on-device Claude Code for your Android phone. No root, no cloud VM.
> L44: "Native" means it runs on your phone, not on a remote machine. Anthropic doesn't publish an Android version, so Pat
> L68: This project helps you run the Claude Code CLI on an Android device. At its base it is very close to the standard e

## 星数曲线

```mermaid
xychart-beta
    title "ferrumclaudepilgrim/claude-code-android 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 334 --> 425
    line [341, 345, 346, 347, 348, 351, 356, 369, 373, 376, 377, 382, 387, 389, 391, 392, 396, 402, 403, 405, 410, 412, 414, 418]
```

2026-11-18 341 → 2026-12-17 418（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2418f29db438` · [字段定义](../../DATASET.md)*
