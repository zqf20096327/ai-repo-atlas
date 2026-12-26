# wilbeibi/catchup

⭐ 92 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wilbeibi/catchup) · [官网](https://catchup.pages.dev/) · 个人维护

**本地 CLI：在多个 coding agent 间移交并恢复会话**

CatchUp 是一个本地优先的命令行工具，解决在多个 AI coding agent 之间继续同一任务的问题：读取本地会话记录转为 Markdown，通过 catchup fork 在同款或另一款 agent 中恢复工作，无需重新描述任务。支持会话关键字搜索、配额耗尽前的移交、只读导出等；同 agent fork 保留原生会话状态，跨 agent fork 仅以转录播种新会话。MIT 协议，无账号、无托管服务。Windows 提供二进制，macOS 走 Homebrew。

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

- catchup fork --into 在跨 agent 时以转录播种新会话
- 按关键字跨项目、跨 agent 搜索并按 ID 打开会话
- Devin web 会话经 API key 导入，密钥仅发送至其 API 且不存储
- 同 agent fork 走原生 resume 路径以保留真实会话状态

## 适用场景

- Claude Code 用量达到限额时一条命令把会话交给 Codex 继续
- 中途切换工具时避免向新 agent 重新解释任务
- 按关键字找回并继续较早的会话
- 留存任务过程的干净 Markdown 记录

## 场景标签

 · 领域:开发者工具/AI coding agent 工作流

## 证据(README 行号)

> L7: `catchup` is a local-first CLI for cross-agent session handoff: move a coding session from Claude Code to Codex, Cur
> L11: Works with **Claude Code**, **Codex**, **Copilot CLI**, **Cursor**, **Cline**, **Antigravity**, **OpenCode**, **Pi 
> L44: ## Usage

## 星数曲线

```mermaid
xychart-beta
    title "wilbeibi/catchup 星数(近 6 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-24", "2026-12-26"]
    y-axis "stars" 84 --> 93
    line [85, 86, 87, 88, 92, 92]
```

2026-11-27 85 → 2026-12-26 92（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c401c4fea4a7` · [字段定义](../../DATASET.md)*
