# DIYgod/pinky

⭐ 3,727 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/DIYgod/pinky) · 个人维护 · 中文 README

**让 MCP agent 在你监督下操作 iPhone/Android 手机的工具**

Pinky 是桌面端应用（macOS/Windows/Linux），通过 MCP 让 Claude Code、Claude Desktop、Codex、Cursor 或任意支持 MCP 的 agent 操作真实的 iPhone（iOS 16+）与 Android（10-17）手机；用户可在镜像窗口观看、批准支付等风险步骤、随时接管。审批规则由 Pinky 网关强制执行而非依赖对 agent 的指令。手机端的 Pinky 应用可脱离电脑独立执行任务。内置 adb，自带 iOS 开发者磁盘镜像挂载。当前状态为 pre-alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 网关强制审批：支付/发送/删除等步骤需用户点击确认，agent 无法自行批准
- 支持任意 MCP agent 经 stdio 或 HTTP 接入
- 手机端应用可选 DeepSeek/Qwen/Kimi/GLM/Claude/GPT/Gemini 或 Ollama/LM Studio 本地模型独立执行任务
- Android 13+ 提供隐藏第二屏幕，银行/钱包/密码管理应用对 agent 默认不可见

## 适用场景

- 让 Claude Code 等编程 agent 代为操作手机完成日常任务
- 手机上定时执行任务并在条件满足时通知
- 需要人工确认支付与消息发送的自动化流程

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2:  Let AI use your iPhone or Android phone, with you in the loop: any agent from macOS, Windows or Linux, or Pinky its
> L7: Pinky lets any agent (Claude Code, Claude Desktop, Codex, Cursor or a script) operate a real iPhone or Android phone
> L11: - **Any agent, one click.** Settings › Agents connects Claude Code, Claude Desktop, Codex, Cursor and more, and any

## 星数曲线

```mermaid
xychart-beta
    title "DIYgod/pinky 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2803 --> 3811
    line [2887, 2921, 2961, 3003, 3028, 3071, 3202, 3253, 3326, 3356, 3380, 3392, 3425, 3459, 3481, 3509, 3531, 3542, 3563, 3578, 3589, 3604, 3629, 3651, 3660, 3674, 3727]
```

2026-12-01 2,887 → 2026-12-31 3,727（+840）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9c2818886e3d` · [字段定义](../../DATASET.md)*
