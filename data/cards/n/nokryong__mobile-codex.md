# nokryong/mobile-codex

⭐ 109 · Java · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/nokryong/mobile-codex) · 个人维护

**Android 上的 Codex 独立客户端：本地工具、语音与多 agent 协作**

面向 Android 设备的独立 Codex 客户端，APK 内打包 Codex app-server、Git、Python 与 Node.js，无需 PC 服务器或 Termux。用户连接 ChatGPT 账号后可在设备上直接进行代码对话，提供文件搜索与编辑、Git 差异审查、worktree 对比、终端输出查看等本地工具；支持邀请 Claude 或 Gemini 加入会话并用 @ 提及，提供 Codex Live 语音交互，可选安装 Arch Linux ARM 环境以使用官方 Linux ARM64 Codex CLI。会话记录在本地共享于同安装内的多账号之间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APK 内置 Codex app-server、Git、Python、Node.js，设备本地运行文件与命令工具
- 可邀请 Claude 或 Gemini 加入会话，支持 @codex/@claude/@gemini/@all 提及
- Codex Live 语音交互，支持选择语音与语言
- 可选按需下载 Arch Linux ARM 环境，切换使用官方 Linux ARM64 Codex CLI

## 适用场景

- 在手机上直接与 Codex 对话并审查代码改动
- 让 Codex、Claude、Gemini 在同一项目中协作讨论
- 通过语音向 Codex 下达项目指令并听取结果
- 在移动设备上管理 Git 工作区与多项目文件夹

## 场景标签

`多智能体` `语音 Agent` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run Codex on Android, invite Claude or Gemini to the conversation, and review changes in the same project. The APK b
> L11: > Mobile Codex is an independent client. OpenAI does not publish this app. Codex requests require internet access a
> L68: Add Claude or Gemini (Antigravity) from **+ → Invite agents**. They read the conversation so far. Without a partici

## 星数曲线

```mermaid
xychart-beta
    title "nokryong/mobile-codex 星数(近 20 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 73 --> 112
    line [76, 78, 79, 80, 81, 83, 86, 89, 90, 91, 93, 94, 95, 100, 102, 104, 106, 107, 108, 109]
```

2026-11-19 76 → 2026-12-18 109（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `4fbaabf8cc05` · [字段定义](../../DATASET.md)*
