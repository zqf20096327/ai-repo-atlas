# chenshi723/hachineo

⭐ 33 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/chenshi723/hachineo) · [官网](https://github.com/chenshi723/hachineo/releases/latest) · 个人维护 · 中文 README

**把 Android 手机变成本地 AI 编码工作站的非 root 客户端**

面向 Android 设备的原生应用：在手机/平板上运行官方未修改的 Antigravity CLI（agy）与 Codex CLI，支持 Google OAuth、Gemini API key 及 Gemini 兼容自定义端点，最多 16 路并发会话。内置 19 个模块化工具包（共 329 个 Termux 包）供设备端编译与签名 APK，可选 Headless Chromium、Blender、Godot、llama.cpp 等模块，并提供系统闹钟 Cron 定时自主任务、Android 16+ Work Island 实时更新与 10 种界面语言。限制：需 Android 8.0+，Work Island 需 Android 16+；模型推理依赖云端，代码与工具链留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以原生 Java UI（144Hz、零 Gradle）运行官方未修改的 Antigravity CLI
- 19 个模块化工具包覆盖 329 个 Termux 包，无 root/proot 设备端编译与签名 APK
- 多账号/多端点并行：Google OAuth、Gemini API key、自定义 Gemini 兼容端点
- Lean 4 形式化套件（304 个公开定理，0 sorry）与零遥测声明

## 适用场景

- 在没有电脑时用手机/平板进行本地 AI 辅助编码与构建
- 通过 Cron 定时让 AI 在夜间自动执行审计任务
- 在平板上用三栏布局同时查看聊天、终端与 Git diff

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Turn your Android phone or tablet into a real local AI coding workstation: run the official unmodified Antigravity
> L41: |**Multiple accounts & endpoints in parallel**|Mix & match **official unmodified Google `agy`** (Free / Pro / Ultra
> L68: Android already runs on a Linux kernel. When you use AI on a phone and the model needs to actually do something (wr

## 星数曲线

```mermaid
xychart-beta
    title "chenshi723/hachineo 星数(近 14 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 0 --> 36
    line [3, 10, 14, 19, 17, 18, 20, 21, 23, 25, 28, 30, 32, 33]
```

2026-12-14 3 → 2027-01-01 33（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f6b23c9b77b8` · [字段定义](../../DATASET.md)*
