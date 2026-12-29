# zephyr7030/DroidBridge

⭐ 80 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**安卓设备上的 MCP 服务器：让 AI 代理查看并操作你的手机**

运行在 Android 手机上的 MCP 服务器，使 ChatGPT、Gemini、Claude 等代理能连接并操作手机，无需 PC 或 ADB。提供应用版（Accessibility/Shizuku）与 root 版（Magisk/KernelSU/APatch）两种形态，支持副屏操作、悬浮窗监控、随时停止代理、配对授权与撤销。自动化任务保存于手机，按时间、通知、网络变化等触发，无需代理在线。支持内置 Tailscale、Cloudflare Tunnel（root 版）、OpenAI 官方隧道与本地 MCP 四种连接方式。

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

- 安卓端 MCP 服务器，支持 MCP 2026-07-28 及 2025-03-26 等多个版本端点
- 四种连接方式：内置 Tailscale、Cloudflare Tunnel、ChatGPT 官方隧道、本地 MCP
- 副屏操作与悬浮窗监控，音量键三连按随时停止代理
- 自动化任务本地保存运行，支持时间/通知/网络变化等触发条件

## 适用场景

- 用自然语言让代理设置闹钟、回复短信、统计购物车总价
- 代理在副屏工作时自己继续使用手机
- 设置无需代理参与的定时自动化任务
- 通过远程连接在电脑或网页端代理上操控手机

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  An MCP server that runs on your Android phone, so ChatGPT, Gemini, Claude and other agents can use it.
> L176: The endpoint speaks MCP 2026-07-28 and also serves clients that begin with `initialize` (2025-03-26, 2025-06-18 an

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/DroidBridge 星数(近 24 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 25 --> 85
    line [30, 31, 32, 34, 36, 38, 39, 40, 43, 45, 47, 48, 49, 50, 51, 53, 55, 56, 58, 71, 76, 78, 80, 80]
```

2026-11-30 30 → 2026-12-29 80（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `8a709b8abca5` · [字段定义](../../DATASET.md)*
