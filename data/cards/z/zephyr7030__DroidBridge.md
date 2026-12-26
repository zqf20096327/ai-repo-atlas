# zephyr7030/DroidBridge

⭐ 76 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**Android 上的 MCP 服务器：让 AI agent 看见并操作手机**

运行在 Android 13–17 设备上的 MCP 服务器，向 ChatGPT、Gemini、Claude 等 agent 提供屏幕视觉操作、应用管理、文件系统、命令执行、网络诊断与自动化管理等工具，无需 PC 或 ADB。提供普通版（Accessibility/Shizuku）与 root 版（Magisk/KernelSU/APatch）两种发行形式，APK 与 Magisk 模块 ZIP 安装。连接方式含内置 Tailscale、root 版内置 Cloudflare Tunnel、ChatGPT 官方隧道与本地 MCP；agent 需 6 位配对码配对，可随时撤销。无自有服务器、不收集使用数据。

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

- 8 类 MCP 工具：visual/android/filesystem/command/network/automation/task_control/context，并标注只读或可变更
- agent 在第二屏工作，用户可随时接管；音量键三连按可停止
- Automations 保存于手机，按时间/通知/网络变化触发，无需 agent 在场
- 三种远程通道：内置 Tailscale、Cloudflare Tunnel（root 版）、ChatGPT 官方隧道

## 适用场景

- 让手机上的 Gemini/Claude 帮我回短信、设闹钟、整理文件
- 在外面远程让 agent 操作家里的手机完成操作
- 把一次性的操作存成定时自动化，不需要 agent 一直在线

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  An MCP server that runs on your Android phone, so ChatGPT, Gemini, Claude and other agents can use it.
> L7:  An MCP server that runs on your Android phone, so ChatGPT, Gemini, Claude and other agents can use it.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `1500d6fbccf5` · [字段定义](../../DATASET.md)*
