# yuga-hashimoto/and-code

⭐ 602 · Kotlin · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yuga-hashimoto/and-code) · [官网](https://yuga-hashimoto.github.io/and-code/) · 个人维护 · 中文 README

**在 Android 本地运行 AI 编程 agent 的原生 GUI 客户端**

Kotlin/Jetpack Compose 编写的 Android 原生应用，通过 PRoot Linux 运行时在手机上运行 OpenCode、Claude Code、Google Antigravity、OpenAI Codex 四个官方 CLI，无需终端或 PC；也可远程连接 PC/Mac/Linux 上的 OpenCode 服务器并在会话中途切换运行时。提供工具审批、diff 审查、内嵌终端、cron 定时任务、语音/唤醒词、MCP 服务器管理等功能。本地优先、自带账号或 API key，声明与所接入厂商无隶属关系。APK 通过 F-Droid、Obtainium 与 GitHub Releases 分发。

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

- PRoot 沙箱内一键安装 4 个官方 agent CLI（Alpine/Debian rootfs）
- 本地与远程 OpenCode 运行时中途无缝切换（handoff）
- 工具审批、diff 审查、内嵌 PTY 终端与实时流式输出
- 内置可选 MCP 服务器：浏览器控制、Android 设备控制、设置管理

## 适用场景

- 在手机上运行编程 agent 修改和管理 Git 仓库代码
- 通过局域网/Tailscale/二维码连接 PC 上的 OpenCode 服务器
- 用 cron 定时任务或桌面小组件自动触发提示词
- 让 agent 自动化 Android 设备 UI 操作与无线 ADB 测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **Run Claude Code, OpenAI Codex, OpenCode, and Google Antigravity locally on Android through a native GUI — no term
> L12: AndCode brings official AI coding agents to your phone in a touch-first Kotlin/Jetpack Compose app. Run agents dire

## 星数曲线

```mermaid
xychart-beta
    title "yuga-hashimoto/and-code 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 305 --> 618
    line [331, 357, 367, 380, 389, 403, 412, 422, 427, 433, 441, 444, 450, 463, 477, 489, 497, 505, 518, 528, 541, 554, 561, 570, 576, 586, 592]
```

2026-11-25 331 → 2026-12-24 592（+261）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `e32bdfd1c51d` · [字段定义](../../DATASET.md)*
