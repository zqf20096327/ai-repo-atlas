# heikeyangle-code/pi-android

⭐ 47 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/heikeyangle-code/pi-android) · 个人维护 · 中文 README

**基于官方 Pi SDK 的原生 Android AI 编程代理客户端**

第三方 Android 前端，直接运行上游 Pi Coding Agent 1.10.0 SDK（Node.js sdk-host 原样调用），提供 Ubuntu 24.04 容器与可选原生 Termux 双 Linux 运行时、多标签 PTY 终端、字级 diff、/tree 会话分支与 Mobile Virtual TUI。面向希望在手机上进行代理式编程的开发者。要求 Android 8.0+ arm64；推荐 targetSdk=28 的 sideload APK，Termux 子系统仅限该变体。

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

- 直接运行官方 Pi 1.10.0 SDK，~/.pi 扩展/技能/模板与桌面端一致
- Ubuntu 24.04 容器（TAWCROOT/PRoot/Proroot/Chroot 四引擎）+ 可选原生 Termux 双系统
- OAuth / API key / 自定义中转接入模型，会话以 JSONL 本地存储并支持 /tree 分支
- 支持 MCP 2026-07-28 协议与 80 列 Mobile Virtual TUI

## 适用场景

- 在手机上让 AI 代理读取、编辑项目文件并运行测试
- 复用桌面 Pi 的扩展、技能与 MCP 服务器配置
- 通过 Ubuntu/Termux 本地环境执行命令行工具链

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A native Android AI coding agent built directly on the official Pi SDK — Dual-System Linux (Ubuntu 24.04 + Native T
> L31: - **Official Pi 1.10.0 Core, 100% Desktop Parity**: Runs `@earendil-works/pi-coding-agent` directly over a typed JS
> L51: Point Pi at any internal project or external folder so the agent can read files, apply edits with word-level inline

## 星数曲线

```mermaid
xychart-beta
    title "heikeyangle-code/pi-android 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 20 --> 49
    line [22, 24, 25, 26, 30, 31, 32, 34, 37, 38, 40, 41, 40, 43, 45, 47]
```

2026-11-20 22 → 2026-12-19 47（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ff774b49517e` · [字段定义](../../DATASET.md)*
