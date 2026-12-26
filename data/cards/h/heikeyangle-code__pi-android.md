# heikeyangle-code/pi-android

⭐ 56 · Kotlin · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/heikeyangle-code/pi-android) · 个人维护 · 中文 README

**面向 Android 开发者的原生 AI 编码代理客户端**

基于上游 Pi Coding Agent SDK（@earendil-works/pi-coding-agent 1.11.0）的第三方原生 Android 前端，非官方 Pi 团队出品。内置 Ubuntu 24.04 容器（TAWCROOT/PRoot/Proroot/Chroot 四种引擎）与可选原生 Termux 双系统 Linux 运行时，通过 Node.js sdk-host 调用官方 SDK，桌面端 ~/.pi/agent 的扩展、技能、MCP 服务器与主题配置可保持兼容。提供 120Hz Compose UI、词级 diff、多标签 PTY 终端、80 列 Mobile Virtual TUI、JSONC models.json 自定义接入与 /tree 会话分支。要求 Android 8.0+ arm64，以侧载 APK 分发，数据与凭据仅存本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Ubuntu 24.04 容器与可选原生 Bionic Termux 双系统 Linux 运行时
- 直接运行官方 Pi 1.11.0 SDK，~/.pi 扩展、技能与 MCP 服务器生态兼容
- OAuth、API key 与自定义 relay 三种接入方式，JSONL 会话本地存储与 /tree 分支
- 80 列 Mobile Virtual TUI 渲染桌面 Pi 终端扩展

## 适用场景

- 在 Android 手机上运行 AI 编码代理读写项目文件并执行测试
- 在移动设备上复用桌面端已有的 Pi 扩展与 ~/.pi 配置
- 本地管理 Ubuntu/Termux 双运行时并连接多种模型接入方式

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A native Android AI coding agent built directly on the official Pi SDK — Dual-System Linux (Ubuntu 24.04 + Native T
> L108: Pi for Android is a third-party native Android client built directly on top of the official upstream Pi Coding Age

## 星数曲线

```mermaid
xychart-beta
    title "heikeyangle-code/pi-android 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 59
    line [24, 25, 26, 30, 31, 32, 34, 37, 38, 40, 41, 40, 43, 45, 47, 48, 50, 51, 56, 56]
```

2026-11-27 24 → 2026-12-26 56（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `442764d73a47` · [字段定义](../../DATASET.md)*
