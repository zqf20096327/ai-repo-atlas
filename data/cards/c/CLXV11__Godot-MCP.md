# CLXV11/Godot-MCP

⭐ 3 · Kotlin · 推送 2026-12-12 · [GitHub](https://github.com/CLXV11/Godot-MCP) · [官网](CLXV11.github.io) · 个人维护

**Android 端 AI Agent 控制器，连接 Godot 4 的 MCP 服务器**

一个 Jetpack Compose 构建的 Android 应用，通过 HTTP/JSON-RPC 2.0 连接 Godot 4 编辑器插件提供的 MCP 服务器（22 个场景、脚本、文件系统与诊断工具），运行跨 OpenAI 兼容端点、Anthropic Messages 与 Firebase AI Logic 的多轮持久 Agent 循环，支持多模态图片/文件附件、会话历史持久化、后台执行、多 API Key 轮换与工具失败熔断。使用方式：安装 Godot 4 编辑器插件（Godot 4.0–4.8）、配置 MCP 端点与应用内 Provider API Key；本地构建需 Gradle 与 .env 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 JSON-RPC 2.0 调用 Godot MCP 服务器的 22 个内置工具
- 13 个 Provider 预设，含多行 Key 自动轮换与 429 退避
- Android dataSync 前台服务实现后台 Agent 循环执行
- 滑动窗口上下文预算与工具失败熔断（最多 1 次重试）

## 适用场景

- 在 Android 设备上通过对话 Agent 操作 Godot 4 场景与脚本
- 经 ADB 端口转发远程控制桌面/工作站上的 Godot 工程
- 多 Provider 间切换并管理多个 API Key 的自动轮换

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L14: Godot MCP replaces raw terminal loops on Android with a neutral matte-obsidian Jetpack Compose controller paired wi
> L74: 1. **Install the Editor Plugin (`v0.4.0`):** Copy `addons/godot_mcp_android/` (or extract `godot_mcp_android_v0.4.0

## 星数曲线

```mermaid
xychart-beta
    title "CLXV11/Godot-MCP 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fe9a7490eab4` · [字段定义](../../DATASET.md)*
