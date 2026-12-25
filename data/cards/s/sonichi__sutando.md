# sonichi/sutando

⭐ 413 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/sonichi/sutando) · [官网](https://sutando.ai) · 个人维护

**个人自托管 AI 助手：语音会议通话自动化与自改进**

运行在个人 Mac 上的开源 AI Stand（命名源自 JoJo）：白天实时处理语音、屏幕、会议与电话，空闲时运行自主构建循环，检测用户工作模式并自行生成缺失能力。核心 agent 复用用户已登录的 Claude Code 或 Codex CLI 会话，无需另付 per-token API key；语音与通话走 Gemini Live（WebSocket :9900/:3100），支持 Telegram/Discord/邮件等多通道，可跨多台 Mac 迁移协调。状态为 Alpha，电话功能需 Twilio + ngrok 外部配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 核心 agent 复用 Claude Code 或 Codex CLI 会话，无独立 per-token API key
- Gemini Live 实时语音代理与 Twilio 电话通话服务（独立 WebSocket 进程）
- 自主构建循环：每 15 分钟 cron 检查任务目录、健康检查并生成新能力
- 可从手机语音远程操控：屏幕共享、截图问答、文件修改

## 适用场景

- 开会时让 AI 代我加入 Zoom/Google Meet 并产出会议纪要
- 工作时语音口述让我替你改文档、查屏幕、拨打电话留 message
- 在第二台 Mac 上 24/7 接听电话，主力机保持轻量

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **My AI Stand — Realtime by Day, Rewriting Itself by Night.**
> L94: - **Core agent** (Claude Code or Codex CLI) — executes tasks with full system access. The persistent CLI session pr
> L61: **Get better on its own.** When you're not giving it tasks, Sutando runs an autonomous build loop — it monitors its

## 星数曲线

```mermaid
xychart-beta
    title "sonichi/sutando 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-25"]
    y-axis "stars" 411 --> 415
    line [412, 413, 412, 413, 414, 413, 413]
```

2026-11-26 412 → 2026-12-25 413（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `4d0336f06361` · [字段定义](../../DATASET.md)*
