# zephyr7030/DroidBridge

⭐ 51 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**安卓设备上的 MCP 服务器：让 AI agent 远程操作手机**

在 Android 设备本地运行的 MCP 服务器，向 ChatGPT、Claude、Gemini 等 agent 开放 8 类工具（屏幕观察与触控、应用与剪贴板、文件系统、shell 命令、网络诊断、自动化编排等），每个工具带 readOnlyHint/destructiveHint 等安全注解。提供两种形态：普通 App 版（Accessibility/Shizuku）与 root 模块版（Magisk/KernelSU/APatch，开机自启）。agent 通过 OpenAI Secure MCP Tunnel、内置 Tailscale Funnel、自建 HTTPS 隧道或本地回环端口接入，配一次性配对码 OAuth。支持把一次性指令保存为定时/事件触发的自动化，脱离 AI 会话持续运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 类 MCP 工具：屏幕视觉操作、应用控制、文件、shell、网络、自动化等
- 三种接入方式：ChatGPT 官方隧道、内置 Tailscale Funnel、本地回环 Streamable HTTP
- 自动化在设备本地保存并按 RRULE/间隔/事件触发，无需 AI 会话在线
- App 版与 root 模块版双形态，root 版开机自启且支持 root 身份执行命令

## 适用场景

- 让 ChatGPT/Claude 直接在手机上完成点击、输入等操作
- 把一次性指令保存为定时自动化任务持续执行
- 通过 root 版在无界面后台运行设备任务
- 在手机上诊断 DNS/TCP/TLS 或抓包分析网络问题

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An on-device MCP server for Android.
> L42: |**Local MCP**|Agents on the same device, or on a computer over `adb forward`|Streamable HTTP on `127.0.0.1:8765/mc
> L63: Ask an agent once and the phone keeps doing it. Automations are saved on the device and run without

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/DroidBridge 星数(近 19 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 24 --> 53
    line [26, 27, 28, 30, 31, 32, 34, 36, 38, 39, 40, 43, 45, 47, 48, 49, 50, 51, 51]
```

2026-11-21 26 → 2026-12-20 51（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `0cc73835c946` · [字段定义](../../DATASET.md)*
