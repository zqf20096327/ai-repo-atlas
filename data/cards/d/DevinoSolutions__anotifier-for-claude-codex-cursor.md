# DevinoSolutions/anotifier-for-claude-codex-cursor

⭐ 38 · JavaScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/DevinoSolutions/anotifier-for-claude-codex-cursor) · [官网](https://anotifier.io) · 组织维护

**为 AI 编码代理提供桌面与手机通知的工具**

面向 AI 编码代理的通知工具：当 Claude Code、Codex CLI、Gemini CLI、Cursor、Antigravity CLI 等完成任务或需要输入时，发送桌面 toast、ntfy 手机推送、webhook（Slack/Discord/Telegram）与终端铃声。安装向导自动检测平台与已装工具并接入其原生 hook 系统，支持免打扰时段、按项目覆盖、去重防双发、专注时抑制提醒。零生产依赖，仅用 Node.js 内建模块，支持 Windows/macOS/Linux/WSL。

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

- 一个统一配置接入五类 AI 编码工具的 hook，向导自动接线
- ntfy 手机推送无需账号，支持备用服务器 fallback
- 丰富通知内容：显示代理实际输出、任务时长、Codex 权限请求即时提醒
- 零依赖，纯 Node.js 内建模块实现

## 适用场景

- 让 Claude Code 跑长任务时离开电脑，手机收到完成推送
- Codex 请求运行权限时第一时间收到提醒
- 多项目并行开发时按文件夹设置不同通知渠道与免打扰时段

## 场景标签

 · 领域:开发者工具/通知

## 证据(README 行号)

> L3:  Desktop & phone notifications for AI coding agents
> L35:  Desktop toasts on the laptop and ntfy push notifications on the phone — Claude Code task complete, Codex needs inp
> L116: Claude Code, Codex, and Cursor all run inside VS Code. **anotifier** hooks directly into each tool's native hook s

## 星数曲线

```mermaid
xychart-beta
    title "DevinoSolutions/anotifier-for-claude-codex-cursor 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-12", "2026-12-29"]
    y-axis "stars" 35 --> 39
    line [36, 37, 38, 38]
```

2026-11-30 36 → 2026-12-29 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1143332251d9` · [字段定义](../../DATASET.md)*
