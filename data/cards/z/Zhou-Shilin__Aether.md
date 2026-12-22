# Zhou-Shilin/Aether

⭐ 822 · Kotlin · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/Zhou-Shilin/Aether) · [官网](https://aether.baimoqilin.com) · 个人维护 · 中文 README

**面向 Android/iOS 的本地通用 AI Agent 应用**

Aether 是一款运行在 Android 与 iOS 上的通用 AI Agent 应用，基于 Pi 框架构建，提供工具调用、扩展生态与本地 Alpine Linux 环境（可执行 shell 命令）。扩展以 zip 包导入，官方提供 Web 搜索、MCP 网关、自主子代理等适配扩展；Android 可选集成 Shizuku 与 Termux。通过 App Store 与 GitHub Releases 分发，由个人开发者在业余时间维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 Pi 框架的 Agent 执行引擎与 LLM provider 兼容层
- 支持加载标准 Pi Extensions，并提供移动端 Extension API
- 内置 Alpine Linux 环境，开箱运行 shell 命令与工具
- 官方扩展含 MCP 网关（Stdio/HTTP/SSE/Unix socket）与并行子代理

## 适用场景

- 在手机上运行具备工具调用能力的 AI Agent
- 通过 MCP 网关把外部工具接入移动端 Agent
- 在移动设备的 Linux 环境中执行命令行任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6:  A stunning, localized, highly extensible general-purpose AI Agent for Android and iOS.
> L26: **Aether** is dedicated to bringing a modern, local AI Agent experience to mobile devices (Android and iOS). Built 
> L52: - **Pi Harness Kernel**: Powered by the Pi framework, providing the widest LLM provider compatibility and a lightwe

## 星数曲线

```mermaid
xychart-beta
    title "Zhou-Shilin/Aether 星数(近 21 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 776 --> 826
    line [782, 780, 781, 782, 783, 787, 791, 795, 796, 798, 800, 802, 804, 805, 810, 814, 815, 817, 819, 822, 822]
```

2026-11-23 782 → 2026-12-22 822（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1b5e07ef0035` · [字段定义](../../DATASET.md)*
