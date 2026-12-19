# zephyr7030/DroidBridge

⭐ 51 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/zephyr7030/DroidBridge) · 个人维护 · 中文 README

**安卓设备上的 MCP 服务器：让 AI agent 直接操作手机**

在 Android 手机本地运行的 MCP 服务器，通过 OpenAI 官方安全隧道接入 ChatGPT，也支持本地与远程 MCP 客户端接入。提供屏幕观察与触控、应用与通知管理、文件系统、shell 命令、网络诊断、自动化任务等工具集；自动化任务保存于设备并按计划/事件独立运行。分普通 App 版（Accessibility/Shizuku）与 root 版（Magisk/KernelSU/APatch，开机后台运行）。要求 Android 13–17，arm64-v8a 或 x86_64 APK，无遥测、Apache-2.0 开源。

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

- MCP 工具集覆盖屏幕交互、应用/文件/shell/网络操作
- 设备端自动化任务：触发器+步骤编排，脱离对话独立运行
- 三种接入方式：ChatGPT 官方隧道、本地 MCP、Tailscale/自定义 HTTPS 隧道
- 工具带 MCP 安全注解，远程接入用一次性配对码与可撤销令牌

## 适用场景

- 让 ChatGPT 等 agent 直接在手机上执行操作
- 设置定时/事件驱动的手机自动化流程
- 通过本地或远程 MCP 客户端管理 Android 设备

## 场景标签

`GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An on-device MCP server for Android.
> L39: |**ChatGPT**|ChatGPT on the web (developer mode)|OpenAI's Secure MCP Tunnel. The phone polls OpenAI over HTTPS; no 
> L40: |**Local MCP**|Agents on the same device, or on a computer over `adb forward`|Streamable HTTP on `127.0.0.1:8765/mc

## 星数曲线

```mermaid
xychart-beta
    title "zephyr7030/DroidBridge 星数(近 18 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19"]
    y-axis "stars" 24 --> 53
    line [26, 27, 28, 30, 31, 32, 34, 36, 38, 39, 40, 43, 45, 47, 48, 49, 50, 51]
```

2026-11-20 26 → 2026-12-19 51（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ba8ae5b1e2b9` · [字段定义](../../DATASET.md)*
