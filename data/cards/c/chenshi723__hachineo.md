# chenshi723/hachineo

⭐ 23 · JavaScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/chenshi723/hachineo) · [官网](https://github.com/chenshi723/hachineo/releases/latest) · 个人维护 · 中文 README

**把 Android 手机变成本地 AI 编码工作站的应用**

HachiNeo 是一个原生 Android 应用，在设备上运行官方未修改的 Antigravity CLI（agy）并接入 Google OAuth、Gemini API key 或自定义 Gemini 兼容端点，使代码、文件与工具链保留在本地。内含 19 个模块化工具包（329 个 Termux 包），支持在手机上编译签名 APK、运行 Chromium/Blender/Godot 等可选模块、系统闹钟 Cron 定时任务、Android 16+ Work Island 进度展示与 10 种语言界面。无 root、无 proot，声明零遥测。需 Android 8.0+（Work Island 需 16+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在设备端运行官方未修改的 Antigravity CLI（agy），支持 3 种接入方式、最多 16 并行会话
- 19 个模块化工具包共 329 个 Termux 包，无 root 在设备上编译签名 APK
- 可选 Ed25519 校验组件：Headless Chromium、Blender、Godot、LibreOffice、llama.cpp 等
- Android 16+ Native Work Island 进度展示与系统闹钟 Cron 无人值守任务

## 适用场景

- 在手机或平板上通过 AI 编码助手编写和构建项目
- 旅行或外出时在设备本地运行编译、签名 APK 等工具链
- 夜间用 Cron 定时让 AI 执行审计类任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Turn your Android phone or tablet into a real local AI coding workstation: run the official unmodified Antigravity
> L37: Most mobile AI tools turn your phone into a dumb screen for someone else's cloud container. **HachiNeo keeps execut
> L63: Android already runs on a Linux kernel. When you use AI on a phone and the model needs to actually do something (wr

## 星数曲线

```mermaid
xychart-beta
    title "chenshi723/hachineo 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1 --> 25
    line [3, 10, 14, 19, 17, 18, 20, 21, 23]
```

2026-12-14 3 → 2026-12-25 23（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6a6446af0160` · [字段定义](../../DATASET.md)*
