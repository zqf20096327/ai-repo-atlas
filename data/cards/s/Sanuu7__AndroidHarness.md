# Sanuu7/AndroidHarness

⭐ 381 · Kotlin · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Sanuu7/AndroidHarness) · [官网](https://androidharness.pages.dev/) · 个人维护

**Android 上的本地 AI 编码 Agent 与聊天助手，无需 PC 和 Root**

Kotlin/Jetpack Compose 编写的原生 Android 应用，包含 Code 与 Chat 两个部分：Code 在项目文件夹内读写文件、经 Shizuku/无线 ADB/Termux 等环境运行 bash/git/python/node、推送 GitHub 并驱动浏览器，每步以工具卡片展示；Chat 提供日常问答、网络检索与语音。支持内置免密 provider、云端 API key 或设备端 GGUF 离线模型。敏感操作需审批，改动可 diff 审查并撤销；本地模型需 64 位设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端完整编码 agent：文件编辑、shell、git、测试、浏览器控制与子 agent
- 多环境 shell：Shizuku、Wireless ADB、可选 root、Termux Linux 工具链、toybox 回退
- 内置免密 provider 免注册即用，GGUF 模型可完全离线运行
- MCP 服务器（stdio/HTTP）与 npm/GitHub 插件安装，21 种界面语言

## 适用场景

- 在手机上直接修改和运行代码项目，无需电脑
- 无网络环境下用本地模型继续编码和问答
- 把应用设为系统助手，跨应用提问屏幕内容

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: **An AI coding agent and chat assistant that runs on your Android phone.**
> L21: AndroidHarness is a native Android app, written in Kotlin with Jetpack Compose, for working on real code projects f
> L50: - **Free to start.** The built-in keyless provider works without sign-up, and local GGUF models run offline. Cloud 

## 星数曲线

```mermaid
xychart-beta
    title "Sanuu7/AndroidHarness 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 238 --> 394
    line [251, 258, 263, 265, 271, 281, 292, 297, 301, 303, 310, 314, 327, 330, 333, 335, 340, 348, 356, 360, 363, 366, 367, 372, 377, 381]
```

2026-11-26 251 → 2026-12-25 381（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0d0a2b1b051a` · [字段定义](../../DATASET.md)*
