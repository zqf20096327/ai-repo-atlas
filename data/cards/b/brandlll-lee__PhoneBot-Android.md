# brandlll-lee/PhoneBot-Android

⭐ 3 · Kotlin · 推送 2026-11-03 · [GitHub](https://github.com/brandlll-lee/PhoneBot-Android) · 个人维护 · 中文 README

**替用户操作 Android 手机的 AI 代理应用**

PhoneBot 是运行在 Android 手机上的 AI 代理应用：通过无障碍服务执行打开应用、点击、滑动、输入中文等手机操作，结合 OCR 与截图理解页面；模型请求、执行循环、会话恢复与上下文压缩由内置的 Pi 引擎处理，Kotlin + Jetpack Compose 构建界面，引擎进程内嵌 Node。支持多个可配置 Bot、独立虚拟屏并行任务与执行过程可视化。当前处于早期测试阶段，使用维护者提供的测试 APK 或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过无障碍服务执行点击、滑动、输入中文等手机操作，支持 OCR 与截图理解
- 复用 Pi 的服务商、模型目录与认证能力，凭据经 Android Keystore 加密保存
- 支持主屏或独立虚拟屏执行，多个 Bot 可并行，执行过程可视化
- 无需 Root 或 Termux，运行环境内置 APK

## 适用场景

- 用自然语言交代任务，让 AI 代为操作手机应用
- 自动调节系统设置如音量、亮度、闹钟
- 打开相册等应用并让 AI 读取页面内容后汇报

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L8: 住在你手机里的 AI 搭档。替你操作手机，处理日常事务。
> L24: - **替你操作手机。** 打开 App、读取页面、点击、滑动、输入中文、返回和回到主页。需要时使用中英文 OCR 或截图理解页面。
> L122: PhoneBot 使用 Kotlin + Jetpack Compose。独立引擎进程内嵌 Node 和 Pi 官方会话 SDK。Pi 负责模型请求、执行循环、会话恢复和自动压缩，Kotlin 提供 Android 工具。

## 星数曲线

```mermaid
xychart-beta
    title "brandlll-lee/PhoneBot-Android 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `314adcfa9270` · [字段定义](../../DATASET.md)*
