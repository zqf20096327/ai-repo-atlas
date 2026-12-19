# Soodok/Deepseek-Harness-Local-Android

⭐ 634 · Kotlin · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Soodok/Deepseek-Harness-Local-Android) · 组织维护 · 中文 README

**在 Android 手机免 Root 本地运行 DeepSeek Harness AI agent 的运行时 App**

将 DeepSeek Harness agent 以 Android 原生（bionic）Node.js 运行时打进 APK，提供两条执行路线：原生 bionic 直接运行，以及可选的自研免 root 用户态容器（seccomp+SIGSYS，Alpine/Ubuntu 双 rootfs）。内置 20 套编译工具链（clang、JDK 17、gradle、cmake、rustc、go 等）与 57 条目的扩展中心，并通过 176 条 HTTP 路由、42 条自描述目录项、21 个独立开关把手机能力（无障碍、截图、传感器、通知、控制、个人数据）接入 agent；支持 Shizuku 与 Root 三档身份，Root 模式含 dry-run 默认与关键进程保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 bionic 运行时与免 root Linux 容器双路线，共用同一引擎与工作区
- 20 套编译工具链一键安装，支持手机端编译 C/C++、Java/APK 及多语言
- 176 条设备路由将手机操作能力接入 agent，逐项独立授权开关
- MCP 工具表从自描述目录自动派生（42 个工具）

## 适用场景

- 在没有电脑的情况下用手机运行 coding agent 编译和调试项目
- 让 agent 代为操作手机：点按、截图、读通知、查日程
- 免 Root 在手机上跑 glibc CLI 与 apt/apk 装软件

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # DSH Mobile · DeepSeek Harness for Android
> L54: 整套 Node.js 运行时被编译成 Android 原生（bionic）二进制，直接打进 APK。**它不需要「搭建」**——没有 rootfs 要铺、没有伪文件系统要挂、没有软件源要初始化。冷启动只剩三件事：解压（仅首启一次）
> L229: **1354 项权限声明**，真机实收 **432 项**。提供 **176 条 HTTP 路由**、**42 条自描述目录项**，配有 **21 个独立能力开关**——每项能力都要用户单独点头，不是一把梭全开。

## 星数曲线

```mermaid
xychart-beta
    title "Soodok/Deepseek-Harness-Local-Android 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 560 --> 640
    line [566, 570, 575, 578, 581, 588, 594, 595, 598, 597, 598, 603, 606, 608, 612, 614, 615, 618, 620, 624, 620, 621, 629, 634]
```

2026-11-20 566 → 2026-12-19 634（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3271be35e681` · [字段定义](../../DATASET.md)*
