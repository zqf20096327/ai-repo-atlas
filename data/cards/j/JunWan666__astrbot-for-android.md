# JunWan666/astrbot-for-android

⭐ 483 · Kotlin · MIT · 推送 2026-12-20 · [GitHub](https://github.com/JunWan666/astrbot-for-android) · 个人维护 · 中文 README

**在 Android 手机上免 Root 部署和管理 AstrBot 的原生 App**

面向 Android 设备的 AstrBot 本地部署与运行管理器：单个 APK 内置 PRoot Ubuntu、AstrBot 与运行依赖，提供环境初始化、服务启停、状态监控、日志查看、备份恢复与独立在线更新。原生界面用 Kotlin 与 Jetpack Compose 构建，支持中英文，从首页接入 QQ 官方机器人与微信官方 ClawBot，通过内置 WebUI 配置模型、插件与人设；另提供终端、通用任务、SSH、cpolar 等扩展。要求 Android 8.0+/ARM64，无需 Root；模型调用需网络并在 AstrBot 后台配置 API Key。1.5.0 起不再内置 NapCat 与 SnowLuma 组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 APK 内置 PRoot Ubuntu 与 AstrBot，完整包初始化无需另装依赖
- 首页配置 QQ 官方机器人与微信官方 ClawBot，扫码授权接入
- 终端多会话、通用任务启停与日志、备份恢复及跨手机导入
- AstrBot 独立更新，含签名校验、快照与失败回退

## 适用场景

- 在闲置 Android 手机上自托管聊天机器人服务
- 通过 QQ/微信官方机器人接入消息平台并配置模型
- 把手机当作便携 Ubuntu 终端运行自定义程序
- 在局域网内访问和管理 AstrBot 后台

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L29: **AstrBot for Android（AstrBot 运行管理器）** 是面向 Android 设备的 AstrBot 本地部署及运行管理应用。单个 APK 提供 PRoot Ubuntu、AstrBot 与通用运行依赖，支
> L101: 原生 App 管理界面、前台任务和进程，AstrBot 在本机 PRoot Ubuntu 中运行。消息平台通过 AstrBot 调用用户配置的模型；终端、远程访问与其他接入方式独立管理。
> L116: - Android 8.0 / API 26 及以上，ARM64 架构，无需手机 Root。

## 星数曲线

```mermaid
xychart-beta
    title "JunWan666/astrbot-for-android 星数(近 25 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 414 --> 489
    line [420, 421, 426, 428, 430, 431, 436, 440, 444, 452, 451, 455, 456, 457, 456, 461, 464, 467, 469, 472, 474, 479, 480, 482, 483]
```

2026-11-22 420 → 2026-12-21 483（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `58e41ec0858d` · [字段定义](../../DATASET.md)*
