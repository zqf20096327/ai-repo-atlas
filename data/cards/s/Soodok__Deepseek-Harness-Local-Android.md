# Soodok/Deepseek-Harness-Local-Android

⭐ 621 · Kotlin · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Soodok/Deepseek-Harness-Local-Android) · 个人维护 · 中文 README

**在 Android 手机上免 Root 免 Termux 本地运行 DeepSeek Agent**

将 DeepSeek Harness agent 运行时以 Android 原生（bionic）二进制打进 APK，免 root 安装即用；提供双路线运行环境：原生 bionic Node.js 运行时（宣称 2.3 秒冷启动）与可选的自研免 root Linux 容器（Alpine/Ubuntu 双 rootfs）。内置 20 套工具链（clang、JDK 17、gradle、rustc、go 等）支持手机端编译，并通过 176 条 HTTP 路由、42 条自描述目录项与 21 个独立开关把截图、点击、传感器、通知等手机能力暴露给 Agent，支持普通/Shizuku/Root 三档身份。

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

- 原生 bionic 运行时直接打入 APK，宣称冷启动 2.3 秒
- 20 套工具链支持手机端编译 C/C++、Java/APK 与多种语言
- 176 条设备能力路由 + 21 个独立权限开关，Agent 可操控手机
- 自研 seccomp+SIGSYS 免 root Linux 容器，Alpine/Ubuntu 双 rootfs

## 适用场景

- 在手机上本地运行 DeepSeek 编码/执行 Agent
- 在 Android 设备上编译 C、Java/Android 项目
- 让 Agent 代为操作手机（截图、点击、通知、传感器）
- 免 root 在手机上跑 glibc Linux 程序

## 场景标签

`Agent 框架` `编码 Agent` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L54: 整套 Node.js 运行时被编译成 Android 原生（bionic）二进制，直接打进 APK。**它不需要「搭建」**——没有 rootfs 要铺、没有伪文件系统要挂、没有软件源要初始化。冷启动只剩三件事：解压（仅首启一次）
> L158: |**本地推理**|llama.cpp|`llama-server` `llama-cli` `llama-embedding`|

## 星数曲线

```mermaid
xychart-beta
    title "Soodok/Deepseek-Harness-Local-Android 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 555 --> 630
    line [561, 564, 566, 570, 575, 578, 581, 588, 594, 595, 598, 597, 598, 603, 606, 608, 612, 614, 615, 618, 620, 624, 620, 621]
```

2026-11-18 561 → 2026-12-17 621（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `5f1f7424b3da` · [字段定义](../../DATASET.md)*
