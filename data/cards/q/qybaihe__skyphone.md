# qybaihe/skyphone

⭐ 969 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/qybaihe/skyphone) · [官网](https://skyphone.dev) · 个人维护 · 中文 README

**用语音/文字让 ChatGPT 实时操控 Android 手机的工具**

skyphone 提供单二进制 Rust CLI、桌面应用与 Android 独立 APK，通过 WebRTC 将手机屏幕流式传输给 ChatGPT Skydive 实时引擎，实时执行语音或文本指令；也内置 stdio MCP 服务器与 screenshot/tap/swipe 等直接设备工具，可不登录 Skydive 使用。屏幕采集由手机端 scrcpy-server 硬件编码一次，CLI 直接打包 RTP。限制：实时 Skydive 控制需要付费 ChatGPT 订阅，无确认提示与速率限制，仅限自有或授权设备。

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

- 单二进制 CLI + 桌面应用（macOS/Windows）+ Android 13+ 独立 APK
- Zero-Transcode WebRTC：手机 MediaCodec 编码一次，~2% CPU 打包 RTP
- 内置 stdio MCP 服务器（list_devices/screenshot/tap/swipe 等 9 个工具）
- 支持 USB/无线 ADB/模拟器与多设备并发会话

## 适用场景

- 语音让 AI 帮我操作手机查设置、开应用
- 让 Codex/Claude Code 自主诊断并驱动我的手机
- 无需登录云端的本地屏幕预览与设备发现
- 批量并发控制多台测试手机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Set up on your computer in one sentence — control your Android phone by voice with ChatGPT Skydive**
> L24: > **Plan requirement:** Live Skydive control requires an **active paid ChatGPT subscription (Plus, Pro, or ProMax)*
> L180: ### Bundled MCP Tools (`skyphone mcp`, protocol `2024-11-05`)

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `55fa3c120a8f` · [字段定义](../../DATASET.md)*
