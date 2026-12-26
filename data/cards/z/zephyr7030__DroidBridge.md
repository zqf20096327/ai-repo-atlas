# zephyr7030/DroidBridge

⭐ 76 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**安卓上的 MCP 服务器，让 AI 代理查看和操作手机**

运行于 Android 13–17 手机的设备端 MCP 服务器，向 ChatGPT、Gemini、Claude 等 AI 代理暴露屏幕查看、点击输入、文件、命令、通知、网络诊断与自动化等工具。提供普通版 APK（无 root，配合 Shizuku/Accessibility）与 root 版 Magisk/KernelSU/APatch 模块两种形态；远程连接经内置 Tailscale、Cloudflare Tunnel 或自定义隧道，也可走 ChatGPT 官方隧道或本地 MCP。自动化保存在手机上按时或按通知触发，无需代理在场。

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

- 设备端 MCP 服务器，无需 PC 与 ADB，提供 8 类工具（visual/android/filesystem/command/network/automation/task_control/context）
- 第二屏机制：代理在独立屏幕工作，用户可随时停止、接管或代为完成一步
- 自动化保存在手机本地按时/按通知触发，root 版重启后延续
- 远程代理逐个配对审批，6 位配对码一次性、10 分钟有效，可随时撤销

## 适用场景

- 用自然语言让 AI 代理设置闹钟、回复短信、整理下载文件
- 在第二屏让代理自动操作应用，自己继续用手机
- 把常用操作保存为定时或通知触发的自动化任务
- 通过 Tailscale/Cloudflare Tunnel 从网络上的代理远程控制手机

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  An MCP server that runs on your Android phone, so ChatGPT, Gemini, Claude and other agents can use it.
> L44: - **Ask once, keep it running.** Automations are saved on the phone and run on time, or when a notification arrives
> L203: |`visual`|See the screen, tap, multi-tap, swipe, drag, pinch, rotate, type and press keys, up to 30 steps at once;

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/DroidBridge 星数(近 23 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 23 --> 80
    line [27, 28, 30, 31, 32, 34, 36, 38, 39, 40, 43, 45, 47, 48, 49, 50, 51, 53, 55, 56, 58, 71, 76]
```

2026-11-27 27 → 2026-12-26 76（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `19e9b0fc16d7` · [字段定义](../../DATASET.md)*
