# zephyr7030/DroidBridge

⭐ 58 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**让 AI agent 操作 Android 手机的设备端 MCP 服务器**

运行在 Android 手机上的 MCP 服务器，使 Claude、Gemini、ChatGPT 等 agent 能通过自然语言操作手机：屏幕视觉操作、应用启动、通知读写、文件管理与命令执行等，并以 8 类工具暴露能力。提供普通 App 版（Accessibility/Shizuku）与 root 版（Magisk/KernelSU/APatch 模块）两种形态，无需 PC 或 ADB。远程连接支持内置 Tailscale、root 版 Cloudflare Tunnel 与 OpenAI 官方安全隧道；自动化任务保存于手机本地定时或由通知触发执行，不依赖 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端 MCP 服务器，支持本地与远程（Tailscale/Cloudflare Tunnel/OpenAI 隧道）连接
- 8 类工具：视觉操作、应用/通知、文件系统、命令、网络、自动化等，每类标注只读或可变更
- 自动化任务离线运行：定时、日历规则或通知触发，root 版重启后仍持续
- 远程 agent 逐一配对审批，6 位配对码一次性使用，可随时撤销

## 适用场景

- 用自然语言让 agent 帮我设置闹钟、回复短信、清理下载目录
- 把重复的手机操作交给 agent 固化为定时自动化任务
- 远程从电脑或网页端 agent 控制家中的手机

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  An MCP server that runs on your Android phone, so Claude, Gemini, ChatGPT and other agents can use it.
> L174: The endpoint speaks MCP 2026-07-28 and also serves clients that begin with `initialize` (2025-03-26, 2025-06-18 an

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/DroidBridge 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 24 --> 61
    line [27, 28, 30, 31, 32, 34, 36, 38, 39, 40, 43, 45, 47, 48, 49, 50, 51, 53, 55, 56, 58]
```

2026-11-25 27 → 2026-12-24 58（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cbd3f34ba61b` · [字段定义](../../DATASET.md)*
