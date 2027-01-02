# techgniouss/pdagent

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/techgniouss/pdagent) · [官网](https://pypi.org/project/pocket-desk-agent/) · 个人维护 · 中文 README

**自托管 Telegram bot：手机远程控制 Windows PC 与其上的编码 agent**

运行在用户 Windows PC 上的自托管 Telegram bot，通过出站长轮询连接 Telegram，无需开放端口。核心功能分三类：将 Claude Code、Codex、Antigravity 等 coding agent 的审批请求转为手机上的 Approve/Decline 按钮；浏览器或 Telegram 内的实时远程桌面（仅传输屏幕变化部分、支持 Cloudflare/Tailscale 隧道）；桌面控制、文件管理、定时任务与宏录制。AI 聊天与自然语言 PC 控制为可选功能，支持 Gemini/OpenAI/Claude/OpenRouter/NVIDIA 或 Ollama、LM Studio 等本地模型，通过 /aimodel 配置。基础功能（文件、AI 聊天、调度）兼容 macOS/Linux，UI 自动化与远程桌面仅限 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- coding agent 审批转 Telegram 按钮，15 分钟无响应视为 Decline
- 实时远程桌面经私有 HTTPS 隧道，仅传输屏幕变化部分
- 基于 Windows UI Automation 与 OCR 的任意应用按钮/文本操作
- ai_router 按用户配置顺序尝试多个 AI 提供方，支持本地模型

## 适用场景

- 离开电脑时在手机上审批 coding agent 的命令执行请求
- 通过 Telegram 远程查看屏幕、传输文件、控制应用
- 设置定时/重复任务和屏幕文字监视
- 离线环境下用本地模型进行 AI 聊天与 PC 控制

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L10:  A self-hosted Telegram bot for your Windows PC: screen, files, apps and a live remote desktop, plus Claude Code, C
> L39: - **Self-hosted:** it runs on your PC and connects out to Telegram. No account, no open ports, no subscription.
> L67: - **AI chat and computer use:** chat, image analysis and natural-language PC control, with a confirmation button be

## 星数曲线

```mermaid
xychart-beta
    title "techgniouss/pdagent 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ebaeef72bd93` · [字段定义](../../DATASET.md)*
