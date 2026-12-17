# zephyr7030/DroidBridge

⭐ 50 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**Android 设备端 MCP 服务器：让 AI agent 操作手机并执行定时自动化**

在 Android 手机上运行 MCP 服务器的工具，提供 App 版（Accessibility/Shizuku）与 root 版（Magisk/KernelSU/APatch）两种形态。通过 OpenAI Secure MCP Tunnel 连接 ChatGPT，或在 127.0.0.1 本地端口以 Bearer token 接入 Codex、Claude Code 等 MCP 客户端；无需 PC 与 ADB（PC 端 agent 可用 adb forward 转发）。提供屏幕观察与触控、应用启动、文件系统、shell 命令、网络诊断等工具集，自动化任务保存在设备上按计划或事件触发运行；每个工具带 readOnlyHint 等安全注解。要求 Android 13–17。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端运行 MCP 服务器，经 OpenAI 官方安全隧道连接 ChatGPT，无需公网端口
- 提供 8 组 MCP 工具：屏幕观察/触控/输入、应用与剪贴板、文件、shell、网络诊断、自动化、任务控制
- 自动化保存在设备上按时间/RRULE/事件触发，root 版开机自启、脱离应用运行
- 每个工具携带 MCP 安全注解（readOnlyHint/destructiveHint/openWorldHint），变更类操作需客户端确认

## 适用场景

- 让 ChatGPT 直接在手机上代为操作应用、输入文本、管理文件
- 配置定时自动化（如每日晨间检查）在无对话状态下持续执行
- 把本地 MCP 客户端（Codex/Claude Code 等）接到手机上控制设备
- root 环境下以 root 身份执行 shell 命令与流量捕获诊断

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An on-device MCP server for Android.
> L40: |**Local MCP**|Agents on the same device, or on a computer over `adb forward`|Streamable HTTP on `127.0.0.1:8765/mc
> L54: Every tool carries MCP safety annotations (`readOnlyHint`, `destructiveHint`, `openWorldHint`), so

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/DroidBridge 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 23 --> 52
    line [25, 26, 27, 28, 30, 31, 32, 34, 36, 38, 39, 40, 43, 45, 47, 48, 49, 50]
```

2026-11-18 25 → 2026-12-17 50（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `631dfa6644db` · [字段定义](../../DATASET.md)*
