# DevinoSolutions/anotifier-for-claude-codex-cursor

⭐ 38 · JavaScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/DevinoSolutions/anotifier-for-claude-codex-cursor) · [官网](https://anotifier.io) · 组织维护

**为 AI 编码 agent 提供桌面与手机完成/待输入通知的工具**

一个面向 AI 编码工具的通知程序：通过各工具的 hook 机制，在 Claude Code、Codex CLI、Cursor、Gemini CLI、Antigravity CLI 任务完成或需要输入时发送桌面 toast、ntfy 手机推送、Slack/Discord/Telegram webhook 及终端响铃。npx 一条命令的 setup 向导自动检测平台与已装工具并写入 hook 配置，共享一份 ~/.anotifier/config.json，支持免打扰时段、按项目覆盖、重复通知去重。仅依赖 Node.js 内置模块，无 npm 生产依赖，License 为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- npx setup 向导自动检测平台与已装 AI 工具并写入 hook
- 桌面 toast + ntfy 手机推送 + webhook + 终端响铃多通道
- 纯 Node.js 内置模块，零依赖
- 免打扰时段、snooze、按项目覆盖与原子去重

## 适用场景

- AI 编码 agent 后台跑长任务时，完成或等待输入及时收到提醒
- 离开电脑时通过 ntfy 在手机上接收 agent 通知
- 多个 AI 工具共用一份统一的通知配置

## 场景标签

 · 领域:开发者工具/AI 编码辅助

## 证据(README 行号)

> L3:  Desktop & phone notifications for AI coding agents
> L107: All five tools are wired automatically by the setup wizard. No manual config editing needed. For Claude Code, Code
> L117: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "DevinoSolutions/anotifier-for-claude-codex-cursor 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-12-06", "2026-12-12", "2026-12-13"]
    y-axis "stars" 34 --> 39
    line [35, 36, 37, 38, 38]
```

2026-11-14 35 → 2026-12-13 38（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8a694e322200` · [字段定义](../../DATASET.md)*
