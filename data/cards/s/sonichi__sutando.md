# sonichi/sutando

⭐ 413 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/sonichi/sutando) · [官网](https://sutando.ai) · 个人维护

**自托管的个人 Mac AI 助手：语音/会议/来电代办与自主构建**

运行在用户自己的 Mac 上的开源个人 AI 代理，通过 Claude Code 或 Codex CLI 会话驱动，无需按 token 计费的核心 API key。提供实时语音（Gemini Live）、屏幕读取与改写、代接 Zoom/Google Meet 会议、代打电话（Twilio）、多渠道触达（Telegram/Discord/邮件/电话）等能力；空闲时运行每 15 分钟一次的自主循环，监控自身健康、学习用户模式并构建缺失功能，多数代码由其自行编写。当前为 Alpha 阶段，30 项能力已验证、3 项需外部配置。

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

- 通过所选的 Claude Code 或 Codex CLI 会话运行，核心无需 pay-per-token API key
- 语音代理与会话服务器基于 Gemini Live，浏览器与电话双通道实时交互
- 自主构建循环（cron 每 15 分钟）自检健康、发现技能并编写缺失能力
- 多 Mac 协同：两代理通过 Discord 自行协调服务迁移与 24/7 接听

## 适用场景

- 工作时语音指令让 AI 直接改写屏幕上的文档内容
- 让 AI 代替自己加入会议并生成纪要
- 通过手机语音远程指挥 Mac 完成任务
- 空闲时段让代理自动学习个人工作模式并补齐功能

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5: **My AI Stand — Realtime by Day, Rewriting Itself by Night.**
> L94: - **Core agent** (Claude Code or Codex CLI) — executes tasks with full system access. The persistent CLI session pr
> L101: - Claude Code or Codex CLI — whichever you select

## 星数曲线

```mermaid
xychart-beta
    title "sonichi/sutando 星数(近 8 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-24"]
    y-axis "stars" 410 --> 415
    line [411, 412, 413, 412, 413, 414, 413, 413]
```

2026-11-25 411 → 2026-12-24 413（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `b4d41896e16e` · [字段定义](../../DATASET.md)*
