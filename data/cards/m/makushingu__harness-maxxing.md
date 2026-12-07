# makushingu/harness-maxxing

⭐ 316 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/makushingu/harness-maxxing) · [官网](https://harness-maxxing.com) · 组织维护

**自托管的 Claude Code Web 控制台：持久会话、记忆与定时任务**

部署在自己服务器上的 Web 控制台，为 Claude Code 等编码 Agent 提供持久会话管理：按项目/主题组织多条对话，配 CLAUDE.md 与 memory.md 自动加载的记忆、带预算与触发器的 Agent、定时任务、Webhook 通知流、Telegram 网关、语音消息转写（Whisper 本地或 Groq）及记忆备份到 GitHub。支持切换多种编码 Agent 引擎并声明能力差异，提供每日预算、审批与沙箱机制。通过一条 curl 脚本安装，带引导式 Web 初始化；推荐 2 vCPU/4GB RAM 的专用 VPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务器上的持久会话：关掉终端后可从手机或 Telegram 继续
- 按 workspace/项目/主题分层的 CLAUDE.md + memory.md 自动记忆
- 多引擎适配：Claude Code 默认，另有 Codex、OpenCode、Kimi Code 等及能力矩阵
- Telegram 网关、定时任务、Webhook、每日预算与审批

## 适用场景

- 在自建服务器上长期托管 Claude Code 会话并跨设备续聊
- 给 Agent 设定时任务、预算和审批，让它在无人时也能跑活
- 通过 Telegram 线程与语音和服务器上的 Agent 交互

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: **A self-hosted control room for your AI agents** (Claude Code, Codex, OpenCode, Maxxing Code...). Many persistent
> L42: - **Your server, your account.** It runs the official Claude Code CLI with your own Claude subscription or API key;
> L104: - **Engines** - one coding agent runs the whole of Harness: Claude Code by default, Maxxing Code (beta), Codex, Op

## 星数曲线

```mermaid
xychart-beta
    title "makushingu/harness-maxxing 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 0 --> 347
    line [6, 172, 199, 206, 217, 223, 231, 235, 243, 253, 268, 272, 277, 283, 286, 290, 295, 298, 299, 301, 303, 311, 313, 314, 315, 316, 316]
```

2026-11-07 6 → 2026-12-07 316（+310）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `6038714889ec` · [字段定义](../../DATASET.md)*
