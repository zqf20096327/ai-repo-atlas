# Soodok/Deepseek-Harness-Local-Android

⭐ 629 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Soodok/Deepseek-Harness-Local-Android) · 个人维护 · 中文 README

**在 Android 手机免 Root 免 Termux 本地运行 DeepSeek Agent**

将 DeepSeek Harness AI agent 以 Android APK 形式本地运行的应用：Node.js 运行时编译为 bionic 原生二进制预置进 APK，免 Root、免 Termux、装完即用；另含自研免 root 用户态 Linux 容器（Alpine/Ubuntu 双 rootfs）以兼容 glibc 程序。扩展中心提供 57 个条目、20 套编译工具链（clang、JDK 17、gradle 等）。Agent 通过 176 条 HTTP 路由接入手机能力：屏幕感知、触控执行、传感器、通知、蓝牙、防火墙等，21 个独立开关逐项授权。不提供 X11/Wayland 桌面，图形结果经本地 HTTP + WebView 预览。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 bionic 运行时预置进 APK，冷启动 2.3 秒，断网可启动
- 手机端一键安装 20 套编译工具链（clang/JDK 17/gradle/rustc/go 等）
- 176 条设备路由 / 42 条目录项 / 21 个独立能力开关接入手机操控
- 自研 seccomp+SIGSYS 免 root Linux 容器，Alpine 与 Ubuntu 双 rootfs

## 适用场景

- 在无电脑场景下让 Agent 编译代码、起开发服务并预览
- 让 Agent 代为操作手机：点按、读通知、查日历联系人
- 免 Root 在手机上跑 glibc CLI 工具与完整编译链

## 场景标签

`编码 Agent` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L1: # DSH Mobile · DeepSeek Harness for Android
> L54: 整套 Node.js 运行时被编译成 Android 原生（bionic）二进制，直接打进 APK。**它不需要「搭建」**——没有 rootfs 要铺、没有伪文件系统要挂、没有软件源要初始化。冷启动只剩三件事：解压（仅首启一次）
> L229: **1354 项权限声明**，真机实收 **432 项**。提供 **176 条 HTTP 路由**、**42 条自描述目录项**，配有 **21 个独立能力开关**——每项能力都要用户单独点头，不是一把梭全开。

## 星数曲线

```mermaid
xychart-beta
    title "Soodok/Deepseek-Harness-Local-Android 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 558 --> 635
    line [564, 566, 570, 575, 578, 581, 588, 594, 595, 598, 597, 598, 603, 606, 608, 612, 614, 615, 618, 620, 624, 620, 621, 629]
```

2026-11-19 564 → 2026-12-18 629（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d2d902a1e64e` · [字段定义](../../DATASET.md)*
