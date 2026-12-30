# qybaihe/skyphone

⭐ 1,351 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/qybaihe/skyphone) · [官网](https://skyphone.dev) · 个人维护 · 中文 README

**用语音/文字指挥 AI 实时操控 Android 手机的 Rust CLI 与桌面应用**

以单二进制 Rust CLI、macOS/Windows 桌面应用和 Android APK 三种形态提供：通过 scrcpy-server 在手机端硬件编码 H.264，经 WebRTC 将屏幕流推给 ChatGPT Skydive 实时引擎，由模型执行语音或文字指令。USB/无线 ADB/模拟器均支持，未登录时可本地预览屏幕（不耗配额）；语音与文字控制需付费 ChatGPT 订阅（Plus/Pro/ProMax）。另内置 SKILL.md 与 stdio MCP server（screenshot/tap/swipe/launch_app 等），供 Codex、Claude Code 等 agent 无 Skydive 直接操控设备。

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

- 零转码 WebRTC：手机硬件编码后直接 RTP 打包，约 2% CPU、17–24 fps
- 内置 MCP 工具集（screenshot/tap/swipe/tap_text/launch_app 等）不需 Skydive 登录
- Android 13+ 独立 APK 可脱离电脑/USB/ADB 单独运行
- skyphone skill install 可装进 ~/.codex/~/.claude 等 agent 目录，agent 可自诊断自修复

## 适用场景

- 用语音让 AI 帮我打开设置查电量、操作手机应用
- 让 Codex/Claude Code 通过 MCP 工具自主诊断并操控我的手机
- 调试时对模拟器屏幕发文字指令并自动执行点击滑动

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Set up on your computer in one sentence — control your Android phone by voice with ChatGPT Skydive**
> L24: > **Plan requirement:** Live Skydive control requires an **active paid ChatGPT subscription (Plus, Pro, or ProMax)*
> L192: ### Bundled MCP Tools (`skyphone mcp`, protocol `2024-11-05`)

## 星数曲线

```mermaid
xychart-beta
    title "qybaihe/skyphone 星数(近 8 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 248 --> 1451
    line [348, 767, 969, 1085, 1153, 1219, 1274, 1351]
```

2026-12-21 348 → 2026-12-30 1,351（+1,003）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fe8c4f51ff36` · [字段定义](../../DATASET.md)*
