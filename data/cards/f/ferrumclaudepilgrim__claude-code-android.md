# ferrumclaudepilgrim/claude-code-android

⭐ 445 · Shell · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ferrumclaudepilgrim/claude-code-android) · [官网](https://ferrumclaudepilgrim.com) · 个人维护

**在 Android 手机上本地运行 Claude Code CLI 的安装器与启动器**

社区项目，提供三种在 Android 设备上运行 Claude Code CLI 的路径：Path A 通过 Termux 兼容层运行 Anthropic 官方 Linux 版并附带每日检查更新的启动器（含崩溃检测、版本回退）；Path B 在 proot-distro Ubuntu 中用 Anthropic 官方安装器安装；Path C 使用 Android 内置 AVF Debian 虚拟机（实验性）。README 列出经实测的机型清单、语音模式麦克风补丁，并提供针对 Agent 在个人手机上运行的安全注意事项与故障排查文档。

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

- 三种安装路径：Termux 原生 / proot Ubuntu / AVF 虚拟机
- 启动器每日检查新版，含崩溃检测、备份版本与回退机制
- 为 Termux 音频系统编写麦克风模块，使 Claude Code 语音模式可用
- MIT 许可，无 root 要求，支持 Android 8+

## 适用场景

- 在无桌面电脑时用手机运行 Claude Code CLI
- 通过 Termux:API 与 ADB 让 Agent 操作手机功能（通知、定位、文件）
- 在旧款 Android 手机（Android 8/10）上运行当前版本 Claude Code

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L44: "Native" means it runs on your phone, not on a remote machine. Anthropic doesn't publish an Android version, so Pat
> L68: This project helps you run the Claude Code CLI on an Android device. At its base it is very close to the standard e

## 星数曲线

```mermaid
xychart-beta
    title "ferrumclaudepilgrim/claude-code-android 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 348 --> 446
    line [356, 369, 373, 376, 377, 382, 387, 389, 391, 392, 396, 402, 403, 405, 410, 412, 414, 418, 423, 427, 428, 430, 433, 438, 438]
```

2026-11-25 356 → 2026-12-24 438（+82）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `d4daaac65bb0` · [字段定义](../../DATASET.md)*
