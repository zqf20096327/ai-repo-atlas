# aether-aiagent/aether

⭐ 66 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/aether-aiagent/aether) · [官网](https://aether-aiagent.github.io/aether/) · 组织维护

**在 Android 手机上运行的 AI 编程代理与聊天助手**

Kotlin + Jetpack Compose 编写的原生 Android 应用，分 Code（编程代理：文件读写、shell、git、测试、浏览器工具、子代理）与 Chat（日常问答、研究、写作）两部分。通过 Shizuku、Wireless ADB、可选 root、Termux 工具链或 toybox 回退提供真实 shell 环境；支持内置免密钥 provider、本地 GGUF 离线模型与多家云端 API，并提供插件/MCP 服务器接入、语音、21 种语言界面。从 Google Play 或 GitHub Releases 安装 APK，也可用 JDK 17 + Android SDK 从源码构建。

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

- Code 区提供文件、shell、git、测试与浏览器工具及子代理，每次工具调用有可查看的卡片
- Shell 经 Shizuku / Wireless ADB / 可选 root / Termux Linux 工具链 / toybox 多级环境运行
- 支持内置免密钥 provider、设备端 GGUF 本地离线模型与 OpenAI 兼容端点及回退链
- 插件与 MCP 服务器可从 npm、GitHub、Claude marketplaces 等来源安装

## 适用场景

- 在手机上完成代码项目的编辑、运行测试与推送 GitHub
- 无 PC 环境下用本地离线模型进行日常问答与研究
- 把 Aether 设为系统助手，在其他应用上提问当前屏幕内容

## 场景标签

`AI 助手` `聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **An AI coding agent and chat assistant that runs on your Android phone.**
> L20: Aether is a native Android app, written in Kotlin with Jetpack Compose, for working on real code projects from your
> L45: - **A real coding agent.** File edits, shell, git, tests, browser control and subagents. Every tool call gets a car

## 星数曲线

```mermaid
xychart-beta
    title "aether-aiagent/aether 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 38 --> 68
    line [40, 41, 42, 43, 45, 46, 48, 51, 53, 54, 55, 57, 59, 62, 64, 66, 66]
```

2026-11-26 40 → 2026-12-25 66（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `45dd9a1605f3` · [字段定义](../../DATASET.md)*
