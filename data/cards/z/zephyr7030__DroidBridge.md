# zephyr7030/DroidBridge

⭐ 80 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**Android 上的本地 MCP 服务器：让 AI agent 操作你的手机**

运行在 Android 手机上的 MCP 服务器，使 ChatGPT、Gemini、Claude 等 agent 能查看和操作手机。提供两种版本：无 root 的 App 版（通过 Accessibility/Shizuku 获取权限）和 root 版（Magisk/KernelSU/APatch 模块）。连接方式包括内置 Tailscale、Cloudflare Tunnel（root 版）、ChatGPT 官方隧道和本地 MCP；支持 6 位配对码、agent 撤销、随时停止执行。自动化任务可保存在手机上按时间或通知触发，无需 agent 在线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需 PC 和 ADB，MCP 服务器直接运行在手机上
- Shizuku/root 版支持第二屏操作，用户可同时使用手机
- 自动化任务离线运行，按时间/通知/网络变化触发
- 多连接通道：内置 Tailscale、Cloudflare Tunnel、ChatGPT 官方隧道、本地 MCP

## 适用场景

- 用自然语言让 agent 帮我回短信、设闹钟、清理下载目录
- 在电脑上的 Claude Code/Codex 里远程操作手机
- 设置到点自动执行的手机自动化流程

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  An MCP server that runs on your Android phone, so ChatGPT, Gemini, Claude and other agents can use it.
> L44: - **Ask once, keep it running.** Automations are saved on the phone and run on time, or when a notification arrives
> L176: The endpoint speaks MCP 2026-07-28 and also serves clients that begin with `initialize` (2025-03-26, 2025-06-18 an

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/DroidBridge 星数(近 24 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 22 --> 83
    line [27, 28, 30, 31, 32, 34, 36, 38, 39, 40, 43, 45, 47, 48, 49, 50, 51, 53, 55, 56, 58, 71, 76, 78]
```

2026-11-28 27 → 2026-12-27 78（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b63e02352eee` · [字段定义](../../DATASET.md)*
