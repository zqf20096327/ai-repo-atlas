# wilbeibi/catchup

⭐ 97 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/wilbeibi/catchup) · [官网](https://catchup.pages.dev/) · 个人维护

**开发者的跨 coding-agent 会话交接 CLI：换工具不用重讲任务**

本地运行的命令行工具，用于在 Claude Code、Codex、Cursor、Cline 等十多个 coding agent 之间转移会话：读取本地会话记录生成 Markdown，通过 `catchup fork` 在同一或另一 agent 中继续工作，支持关键词搜索历史会话、按 compaction 边界裁剪上下文、通过 Devin API 导入云端会话。免费开源（MIT），无账号、无托管服务。以 Homebrew 与 Windows 二进制分发，另提供 herdr 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `catchup fork --into` 将会话转录注入另一 agent 继续工作
- 关键词跨项目、跨 agent 搜索历史会话
- 支持从 Devin 网页会话经 API 导入对话与失败命令
- Windows 二进制与 Homebrew 双渠道分发，MIT 开源

## 适用场景

- agent 触发用量上限时把会话交给另一个 agent 接着干
- 中途更换编码工具而不重新解释任务背景
- 按关键词找回并继续旧的 agent 会话

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: `catchup` is a local-first CLI for cross-agent session handoff: move a coding session from Claude Code to Codex, Cur
> L11: Works with **Claude Code**, **Codex**, **Copilot CLI**, **Cursor**, **Cline**, **Antigravity**, **OpenCode**, **Pi 
> L46: Agents: `claude` (cc) · `codex` · `copilot` · `cursor` · `cline` · `agy` (Antigravity) · `opencode` · `pi-agent` · 

## 星数曲线

```mermaid
xychart-beta
    title "wilbeibi/catchup 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-24", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 84 --> 97
    line [85, 86, 87, 88, 92, 93, 95, 96, 96]
```

2026-12-04 85 → 2027-01-02 96（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `de90f74ffb7a` · [字段定义](../../DATASET.md)*
