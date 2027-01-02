# nokryong/mobile-codex

⭐ 123 · Java · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/nokryong/mobile-codex) · 个人维护

**在 Android 上运行 Codex 并邀请 Claude/Gemini 协作的独立客户端**

面向开发者的独立 Android 客户端，通过 ChatGPT 账号登录后在本机运行 Codex app-server，APK 内置 Git、Python 与 Node.js，无需 PC 服务器或 Termux。支持多 agent 会话（邀请 Claude/Gemini 并用 @ 提及）、文件搜索与编辑、Git diff 审查与 worktree 对比、终端交互、会话书签/待办/Markdown 导出，以及插件、Skills 与 MCP 服务器扩展。Codex 请求需联网及兼容账号；Claude/Antigravity 需可选 Linux 环境与各 provider 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APK 内置 Codex app-server、Git、Python、Node.js，在设备本地运行工具
- 多 agent 会话：邀请 Claude/Gemini，@codex/@claude/@gemini/@all 提及寻址
- Git 变更对比、worktree 比较、逐 hunk 暂存/还原等代码审查功能
- 插件/MCP 服务器/SKILL.md 技能导入扩展工作区

## 适用场景

- 在手机上直接与 Codex 对话修改项目代码
- 让 Claude、Gemini 与 Codex 在同一会话中协作讨论
- 在外出时审查 Git 改动并管理待办与会话记录

## 场景标签

`多智能体` `代码审查` `语音 Agent` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run Codex on Android, invite Claude or Gemini to the conversation, and review changes in the same project. The APK b
> L11: > Mobile Codex is an independent client. OpenAI does not publish this app. Codex requests require internet access a
> L96: Add Claude or Gemini (Antigravity) from **+ → Invite agents**. They read the conversation so far. Without a partici

## 星数曲线

```mermaid
xychart-beta
    title "nokryong/mobile-codex 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 91 --> 123
    line [93, 94, 95, 100, 102, 104, 106, 107, 108, 109, 112, 113, 114, 115, 116, 118, 119, 120, 121, 121]
```

2026-12-04 93 → 2027-01-02 121（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `bcf5c20cb221` · [字段定义](../../DATASET.md)*
