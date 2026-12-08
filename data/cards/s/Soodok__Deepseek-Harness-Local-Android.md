# Soodok/Deepseek-Harness-Local-Android

⭐ 614 · Kotlin · MIT · 推送 2026-12-06 · [GitHub](https://github.com/Soodok/Deepseek-Harness-Local-Android) · 个人维护 · 中文 README

**在 Android 手机本地运行 DeepSeek Harness Agent 的运行时应用**

将 DeepSeek Harness Agent 移植到 Android 的 App：一条路径是编译为 bionic 原生二进制的 Node.js 运行时直接打进 APK；另一条是自研免 root 用户态 Linux 容器（seccomp+SIGSYS），提供 Alpine/Ubuntu 双 rootfs。扩展中心提供 20 套工具链（clang/JDK/gradle 等）支持手机端编译，并以 176 条 HTTP 路由、42 条目录项、21 个开关把手机操控能力（截图、点按、传感器、通知等）接入 Agent。提供 APK 安装，不支持 Termux 方式。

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

- 原生 bionic 运行时与免 root Linux 容器双路线，共用同一引擎
- 20 套手机端工具链：clang/JDK 17/gradle/cmake/rustc/go 等
- 176 条设备路由/42 条目录项/21 个独立开关接入手机操控能力
- 扩展中心共 57 个条目，含逆向、组网、调试工具

## 适用场景

- 在无 root 的 Android 手机上本地运行 AI Agent 执行任务
- 在手机上完成 C/C++、Java/APK 等工程的编译构建
- 让 Agent 代为操作手机：点按、读通知、查日程、控制 WiFi 等

## 场景标签

`Agent 框架` `编码 Agent` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L1: # DSH Mobile · DeepSeek Harness for Android
> L54: 整套 Node.js 运行时被编译成 Android 原生（bionic）二进制，直接打进 APK。**它不需要「搭建」**——没有 rootfs 要铺、没有伪文件系统要挂、没有软件源要初始化。冷启动只剩三件事：解压（仅首启一次）
> L225: 有了能编译的环境，接下来是另一半：**这些能力得能被 Agent 真正调用**。而「Agent 到底能替你操作多少东西」，是这一层里更难被补上、我们投入最多的部分。

## 星数曲线

```mermaid
xychart-beta
    title "Soodok/Deepseek-Harness-Local-Android 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 488 --> 625
    line [499, 509, 516, 523, 528, 535, 545, 551, 561, 564, 566, 570, 575, 578, 581, 588, 594, 595, 598, 597, 598, 603, 606, 608, 612, 614, 614]
```

2026-11-08 499 → 2026-12-08 614（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `b7a9b412d9e2` · [字段定义](../../DATASET.md)*
