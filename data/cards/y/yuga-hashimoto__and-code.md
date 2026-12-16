# yuga-hashimoto/and-code

⭐ 518 · Kotlin · MIT · 推送 2026-12-15 · [GitHub](https://github.com/yuga-hashimoto/and-code) · [官网](https://yuga-hashimoto.github.io/and-code/) · 个人维护

**在 Android 上本地运行 AI 编码 agent 的原生 GUI 客户端**

Kotlin/Jetpack Compose 编写的 Android 应用，通过自动配置的 PRoot Linux 运行时在一台手机上安装并运行 OpenCode、Claude Code、OpenAI Codex、Google Antigravity 四个官方编码 CLI，无需终端或 PC；也可通过 LAN/Tailscale/QR 连接 PC 上的 OpenCode 服务器并支持会话中途切换运行时。提供触屏优先的工具审批、diff 查看、内嵌终端、cron 定时提示、语音输入/TTS、MCP 服务器管理与 GitHub PR 徽章等功能。通过 F-Droid、Obtainium 或 GitHub Releases 分发 APK，凭据用 Android Keystore 加密，不带自建后端转发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PRoot Linux 运行时自动安装 Alpine、Git、bash、ripgrep 与四个官方 agent CLI
- 本地与远程 OpenCode 运行时之间的会话中途切换（handoff）
- cron 定时提示、语音+唤醒词、主屏小组件与 Android 数字助理注册
- 内置 opt-in MCP 服务器：and-code-android 设备控制与 and-code-settings 设置管理

## 适用场景

- 在手机上直接运行编码 agent 改代码、审 diff、发起 PR
- 通勤时在手机上开会话，回家通过 handoff 切到 PC 继续
- 用 cron 定时让 agent 自动执行日常提示词任务
- 通过无线 ADB 与设备控制 MCP 在手机上做 dev/QA 自动化

## 场景标签

`编码 Agent` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Run Claude Code, OpenAI Codex, OpenCode, and Google Antigravity locally on Android through a native GUI — no term
> L12: AndCode brings official AI coding agents to your phone in a touch-first Kotlin/Jetpack Compose app. Run agents dire
> L25: > Independent, local-first MIT client — bring your own account or API key. Not affiliated with OpenCode, Anthropic,

## 星数曲线

```mermaid
xychart-beta
    title "yuga-hashimoto/and-code 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 215 --> 545
    line [242, 247, 259, 277, 286, 305, 320, 331, 357, 367, 380, 389, 403, 412, 422, 427, 433, 441, 444, 450, 463, 477, 489, 497, 505, 518]
```

2026-11-17 242 → 2026-12-16 518（+276）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `371e815d2550` · [字段定义](../../DATASET.md)*
