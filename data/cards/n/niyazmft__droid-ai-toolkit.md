# niyazmft/droid-ai-toolkit

⭐ 27 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/niyazmft/droid-ai-toolkit) · [官网](https://github.com/niyazmft/droid-ai-toolkit) · 个人维护

**在非 root Android 上通过 Termux 运行多种 AI 工具的工具包**

面向 Android 设备的自动化工具包：通过 Termux 在非 root 手机上安装和运行 OpenClaw、Gemini CLI、n8n、Ollama、Hermes、Nanobot、Pi、Paperclip 等 AI 工具。核心机制包括绕过内核 renameat2 限制、修补硬编码系统路径、按设备内存（512MB–2048MB）自动配置 Node.js/n8n 限制。提供 curl 一键脚本启动的 TUI 菜单，以及作为客户端驱动同一 install.sh 的 Android APK（F-Droid 审核中）。支持 PM2/termux-services 进程管理与开机自恢复。32 位设备不支持依赖 Rust 编译扩展的工具（Hermes、Nanobot、Ollama）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 非 root Android 上自动安装并修补 OpenClaw、Ollama、n8n 等 AI 工具
- PM2/Termux:Boot 实现服务后台运行与重启恢复
- 配套 Android APK 通过 headless --api 模式驱动同一 install.sh
- 按系统内存自动推荐 Node.js/n8n 内存上限

## 适用场景

- 把旧 Android 手机当作常驻的 AI 工具运行设备
- 在手机上通过 TUI 菜单安装、修复、卸载 AI Agent 与工作流工具
- 需要 OpenClaw 网关在设备重启后自动恢复的场景

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: A high-performance, automated toolkit for running AI tools — OpenClaw, Gemini CLI, n8n, Ollama, Hermes, Nanobot, Pi,
> L109: ```bash
> L113: > 📝 **What happens next:** A first piped run fetches the toolkit checkout into `~/droid-ai-toolkit` and re-execute

## 星数曲线

```mermaid
xychart-beta
    title "niyazmft/droid-ai-toolkit 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-12", "2026-12-21"]
    y-axis "stars" 24 --> 28
    line [25, 26, 27, 27]
```

2026-11-22 25 → 2026-12-21 27（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0c4461c6469e` · [字段定义](../../DATASET.md)*
