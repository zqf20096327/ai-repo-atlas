# yuga-hashimoto/and-code

⭐ 489 · Kotlin · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yuga-hashimoto/and-code) · [官网](https://yuga-hashimoto.github.io/and-code/) · 个人维护

**在 Android 上本地运行 AI 编码 agent 的原生 GUI 客户端**

用 Kotlin/Jetpack Compose 编写的 Android 应用，通过自动配置的 PRoot Linux 运行时在设备上直接运行 OpenCode、Claude Code、Codex、Antigravity 四个官方编码 agent CLI，也可远程连接 PC/Mac/Linux 上的 OpenCode 服务器并支持会话中途切换运行时。提供触控优先的审批、diff 审查、PR 徽章、cron 定时任务、语音输入、内嵌终端与实时预览。以 MIT 许可分发 APK，构建需 JDK 17 与 Android SDK。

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

- 通过 PRoot Alpine/Debian 环境在设备上运行四个官方 agent CLI
- 本地与远程 OpenCode 运行时之间可会话中途切换（handoff）
- 工具审批、diff 审查、PR 徽章等触控优先 GUI
- 内置可选 MCP 服务器：设置管理与 Android 设备控制

## 适用场景

- 在手机上无需终端或电脑即可运行编码 agent
- 通勤时在手机上开始任务，回家在 PC 上继续同一会话
- 用 cron 定时任务在设备上自动执行提示词

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **Run Claude Code, OpenAI Codex, OpenCode, and Google Antigravity locally on Android through a native GUI — no termi
> L11: AndCode brings official AI coding agents to your phone in a touch-first Kotlin/Jetpack Compose app. Run agents dire

## 星数曲线

```mermaid
xychart-beta
    title "yuga-hashimoto/and-code 星数(近 25 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 212 --> 514
    line [237, 241, 242, 247, 259, 277, 286, 305, 320, 331, 357, 367, 380, 389, 403, 412, 422, 427, 433, 441, 444, 450, 463, 477, 489]
```

2026-11-14 237 → 2026-12-13 489（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `02cc2f1a4823` · [字段定义](../../DATASET.md)*
