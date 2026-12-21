# sonichi/sutando

⭐ 413 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sonichi/sutando) · [官网](https://sutando.ai) · 个人维护

**Mac 上的个人 AI 助手：语音操控、代接会议电话、自主写码**

运行于 macOS 的个人 AI agent，提供语音对话、屏幕读写、日历与联系人读取、Zoom/Google Meet 代会、电话拨打、多渠道触达（Telegram/Discord/邮件等）与跨 Mac 迁移。核心机制是通过用户已登录的 Claude Code 或 Codex CLI 会话执行任务，无需另购 API key；空闲时运行 15 分钟一次的自主循环，监控健康、学习用户模式并生成缺失能力。项目处于 Alpha 阶段，30 项功能已验证可用，电话/Telegram/Discord 需外部服务配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 语音实时交互（Gemini Live WebSocket）与电话/会议代接
- 核心 agent 复用用户已登录的 Claude Code 或 Codex CLI 会话，无按 token 计费的核心 API key
- 自主循环每 15 分钟处理 tasks/ 队列、执行健康检查并构建新能力
- 双 Mac 协同：原 agent 通过 Discord 通道自行完成新机配置与服务迁移

## 适用场景

- 工作间隙用语音让它改文档、修文件、查屏幕内容
- 让 agent 代我参加 Zoom/Google Meet 会议并产出纪要
- 外出时用手机语音远程操控家里的 Mac 干活
- 空闲时段让 agent 自主学习我的模式并补齐缺失功能

## 场景标签

`AI 助手` `语音 Agent` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Voice, vision, screen, meetings, calls when I'm engaged. Learns my patterns, ships its own code when I'm not. Runs a
> L94: - **Core agent** (Claude Code or Codex CLI) — executes tasks with full system access. The persistent CLI session pr
> L61: **Get better on its own.** When you're not giving it tasks, Sutando runs an autonomous build loop — it monitors its

## 星数曲线

```mermaid
xychart-beta
    title "sonichi/sutando 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-29", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-21"]
    y-axis "stars" 410 --> 415
    line [411, 412, 413, 412, 413, 414, 413, 413]
```

2026-11-22 411 → 2026-12-21 413（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `607ce991e313` · [字段定义](../../DATASET.md)*
