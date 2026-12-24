# qybaihe/skyphone

⭐ 969 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/qybaihe/skyphone) · [官网](https://skyphone.dev) · 个人维护 · 中文 README

**用语音经 ChatGPT Skydive 实时控制 Android 手机的 Rust CLI**

单一二进制的 Rust CLI 与桌面/Android 应用：通过 scrcpy-server 编码手机屏幕，以 WebRTC 零转码推流到 ChatGPT Skydive 实时引擎，执行语音或文本指令；支持 USB/无线 ADB/模拟器连接、本地预览（不消耗配额）与多设备并发。内置 SKILL.md 与 stdio MCP server，可注册到 Codex/Claude Code/Cursor 由 agent 自主诊断和驱动手机。限制：实时 Skydive 控制需付费 ChatGPT 订阅，无确认提示与限速，仅限自有或授权设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零转码 WebRTC：手机硬件 MediaCodec 编码，约 2% CPU、17–24 fps，H.265 回退
- 内置 MCP 工具集（screenshot/tap/swipe/tap_text/launch_app/nav 等，无需 Skydive 登录）
- skyphone skill install 一步接入 Codex/Claude Code/Cursor，doctor --json 自诊断与修复
- Android 13+ 独立 APK 可脱离电脑运行，支持屏幕标注与语音输入

## 适用场景

- 用语音让 AI 帮我操作手机上的设置和应用
- 让编码 agent 自主连接并检查我的手机状态
- 通过 ADB 预览和调试模拟器屏幕画面
- 同时驱动多台手机执行自动化任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Set up on your computer in one sentence — control your Android phone by voice with ChatGPT Skydive**
> L24: > **Plan requirement:** Live Skydive control requires an **active paid ChatGPT subscription (Plus, Pro, or ProMax)*
> L175: ## 🤖 Use with AI Agents

## 星数曲线

```mermaid
xychart-beta
    title "qybaihe/skyphone 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 286 --> 1031
    line [348, 767, 969]
```

2026-12-21 348 → 2026-12-24 969（+621）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `439ebbf1b68c` · [字段定义](../../DATASET.md)*
