# heikeyangle-code/pi-android

⭐ 56 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/heikeyangle-code/pi-android) · 个人维护 · 中文 README

**在 Android 上原生运行官方 Pi Coding Agent 的第三方客户端**

基于上游 Pi Coding Agent（@earendil-works/pi-coding-agent 1.11.0）SDK 的原生 Android 前端，通过 Node.js sdk-host 以 JSONL 帧协议调用官方核心。内置 Ubuntu 24.04 容器（四种引擎）与可选的原生 Termux 第二系统，复用桌面端 ~/.pi 的扩展、技能、MCP 配置；提供 120Hz Compose 界面、多标签 PTY 终端、字级 diff、7 档思考等级与 /tree 会话分支。数据本地存储，无遥测；仅提供 APK 侧载分发，不上架 Google Play。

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

- 直接运行官方 Pi 1.11.0 SDK，~/.pi 扩展与配置与桌面端兼容
- Ubuntu 24.04 容器（TAWCROOT/PRoot/Proroot/Chroot）+ 可选原生 Termux 双系统
- OAuth、API key 或自定义中继接入 OpenAI/Anthropic/Gemini 端点，会话本地 JSONL 存储
- 支持 MCP 2026-07-28 协议与移动端 Virtual TUI 渲染桌面扩展

## 适用场景

- 在手机上运行编码 agent 读写项目文件并执行测试
- 复用桌面端已有的 Pi 扩展、技能与 MCP 配置
- 无云账号锁定地配置自有 API 端点或中继

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A native Android AI coding agent built directly on the official Pi SDK — Dual-System Linux (Ubuntu 24.04 + Native T
> L31: - **Official Pi 1.11.0 Core, 100% Desktop Parity**: Runs `@earendil-works/pi-coding-agent` directly over a typed JS
> L107: Pi for Android is a third-party native Android client built directly on top of the official upstream Pi Coding Age

## 星数曲线

```mermaid
xychart-beta
    title "heikeyangle-code/pi-android 星数(近 20 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 19 --> 59
    line [22, 24, 25, 26, 30, 31, 32, 34, 37, 38, 40, 41, 40, 43, 45, 47, 48, 50, 51, 56]
```

2026-11-26 22 → 2026-12-25 56（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0767425ffdf9` · [字段定义](../../DATASET.md)*
