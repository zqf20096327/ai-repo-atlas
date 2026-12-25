# Soodok/Deepseek-Harness-Local-Android

⭐ 639 · Kotlin · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Soodok/Deepseek-Harness-Local-Android) · 个人维护 · 中文 README

**在 Android 手机上本地运行 DeepSeek Harness AI Agent 的应用**

DSH Mobile 将 DeepSeek Harness Agent 以原生 APK 形式运行在 Android 设备上，免 Root、免 Termux。核心由三部分组成：手机端编译环境（20 套工具链，含 JDK 17、Clang、Gradle 等，可在手机上编译出签名 APK）、Agent 对设备本身的操控（1354 项权限声明、176 条 HTTP 路由、21 个能力开关，覆盖读屏、点按滑动、传感器、通知、蓝牙、NFC 等，均需用户逐项授权）、以及可选的 Alpine/Ubuntu Linux 容器环境。模型不在 APK 内，推理走用户配置的 API 或模型服务。提供普通/Shizuku/Root 三档运行模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端 20 套工具链编译环境，可打出签名 APK
- 176 条设备 HTTP 路由与 21 个独立能力开关，默认全关、逐项授权
- 免 Root 的 bionic 原生容器与 Alpine/Ubuntu 双 rootfs
- 普通 / Shizuku / Root 三档运行模式，Root 模式设 dry-run 与进程保护约束

## 适用场景

- 在手机上运行编码 Agent 完成克隆仓库、跑测试、编译打包
- 让 Agent 通过无障碍服务操作手机界面并自动校验执行结果
- 没有电脑时在手机本地完成 C/C++/Java 工程的编译构建
- 通过 MCP server 将手机设备能力接入其他 Agent 流程

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # DSH Mobile · DeepSeek Harness for Android · 在手机上完成桌面级工程
> L183: **运行条件：Android 8.0+，64 位 ARM（`arm64-v8a`）。** 模型不在 APK 里，推理走你配置的 API 或模型服务，需要联网。
> L374: - **不是端侧大模型**：模型不在 APK 里，推理走你配置的 API 或模型服务。

## 星数曲线

```mermaid
xychart-beta
    title "Soodok/Deepseek-Harness-Local-Android 星数(近 25 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 583 --> 644
    line [588, 594, 595, 598, 597, 598, 603, 606, 608, 612, 614, 615, 618, 620, 624, 620, 621, 629, 634, 633, 635, 636, 638, 639, 639]
```

2026-11-26 588 → 2026-12-25 639（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4d98db27cfd2` · [字段定义](../../DATASET.md)*
