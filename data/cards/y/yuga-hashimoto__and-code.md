# yuga-hashimoto/and-code

⭐ 463 · Kotlin · MIT · 推送 2026-12-10 · [GitHub](https://github.com/yuga-hashimoto/and-code) · [官网](https://yuga-hashimoto.github.io/and-code/) · 个人维护

**在 Android 手机上以原生 GUI 本地运行 AI 编程 agent 的客户端**

原生 Android 应用，通过触摸界面在手机上运行 OpenCode、Claude Code、Google Antigravity、OpenAI Codex 四种命令行编程 agent：设备端经 PRoot 运行 Alpine Linux（Antigravity 另装 Debian rootfs），也可远程连接 PC/Mac/Linux 上的 OpenCode 服务器（LAN/Tailscale/QR/mDNS 发现）。提供仓库浏览、diff 审查、嵌入式终端、工具审批、定时任务、语音输入/TTS、SSE 流式输出与会话管理；本身不提供模型或账号，认证与推理由各官方 CLI 处理。安装途径为 F-Droid、Releases APK 或源码构建。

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

- 四种编程 agent 支持本机 PRoot 运行，OpenCode 另支持远程连接与中途切换（handoff）
- 嵌入式 PTY 终端、dev server 内嵌实时预览与 agent 可控的 Guest Browser
- 一次性/cron 定时任务、工具审批、会话管理与语音输入+唤醒词
- 支持 8 种语言的本地化界面，凭据经 Android Keystore 加密存储

## 适用场景

- 不用电脑，直接在手机上与编程 agent 对话修改代码仓库
- 在局域网/Tailscale 下远程连接 PC 上的 OpenCode 并在移动中继续会话
- 定时在手机上自动运行提示词并查看运行历史

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: AndCode is a native Android GUI app that brings AI coding agents to your phone. Chat with OpenCode, Claude Code, Go
> L19: > AndCode is an independent, local-first graphical interface that installs or launches supported third-party comman
> L65: - **Dynamic models** — Models, providers, and agents fetched live from your connected agent instance

## 星数曲线

```mermaid
xychart-beta
    title "yuga-hashimoto/and-code 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 207 --> 486
    line [230, 234, 237, 241, 242, 247, 259, 277, 286, 305, 320, 331, 357, 367, 380, 389, 403, 412, 422, 427, 433, 441, 444, 450, 463, 463]
```

2026-11-12 230 → 2026-12-11 463（+233）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `f0723a30edf5` · [字段定义](../../DATASET.md)*
