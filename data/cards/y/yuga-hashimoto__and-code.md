# yuga-hashimoto/and-code

⭐ 497 · Kotlin · MIT · 推送 2026-12-13 · [GitHub](https://github.com/yuga-hashimoto/and-code) · [官网](https://yuga-hashimoto.github.io/and-code/) · 个人维护

**在 Android 本地运行 AI 编码 agent 的原生 GUI 客户端**

Kotlin/Jetpack Compose 编写的 Android 应用，通过 PRoot Linux 运行时在手机上安装并运行 OpenCode、Claude Code、Codex、Antigravity 四个官方 CLI agent，提供触控优先的会话、diff 审阅、工具审批、定时任务、语音输入与内嵌终端等界面；也可经 LAN/Tailscale 远程连接 PC 上的 OpenCode 并支持会话中途切换运行时。独立 MIT 客户端，自带账号或 API key，无后端中转；PRoot 为兼容运行时而非安全沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 PRoot 自动配置 Alpine/Debian 运行时，一键安装 4 个官方 agent CLI
- 支持会话中途在手机与 PC 运行时间切换（handoff），QR/mDNS 零配置发现
- 内置可选 MCP 服务器：Android 设备控制（无障碍/通知/无线 ADB）与设置管理
- 提供 F-Droid、Obtainium 与 GitHub Releases APK 三种安装渠道

## 适用场景

- 不用电脑，直接在手机上运行编码 agent 修改仓库代码
- 出门用手机开始会话，回家经 handoff 在 PC 上继续
- 通过定时任务让 agent 按计划自动执行提示词

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Run Claude Code, OpenAI Codex, OpenCode, and Google Antigravity locally on Android through a native GUI — no term
> L12: AndCode brings official AI coding agents to your phone in a touch-first Kotlin/Jetpack Compose app. Run agents dire
> L216: Requirements: JDK 17, Android SDK, Python 3, network access (first build only)

## 星数曲线

```mermaid
xychart-beta
    title "yuga-hashimoto/and-code 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 216 --> 522
    line [241, 242, 247, 259, 277, 286, 305, 320, 331, 357, 367, 380, 389, 403, 412, 422, 427, 433, 441, 444, 450, 463, 477, 489, 497]
```

2026-11-15 241 → 2026-12-14 497（+256）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `0a0ff4f7c707` · [字段定义](../../DATASET.md)*
