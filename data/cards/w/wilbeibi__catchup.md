# wilbeibi/catchup

⭐ 87 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/wilbeibi/catchup) · [官网](https://catchup.pages.dev/) · 个人维护

**在多个 AI 编码代理间移交并恢复会话上下文的本地 CLI**

catchup 是一个本地优先的命令行工具，用于在 AI 编码代理之间交接会话上下文：读取本地会话记录生成干净的 Markdown，通过 fork 在同一代理或不同代理中恢复工作（如把 Claude Code 会话交给 Codex）。支持按关键词搜索历史会话、按 id 打开会话、保留失败的工具调用记录；提供配额到期前的提示（statusline 显示与 Codex 回合结束提醒）。只读除 fork 外，一次只处理一个代理，不合并历史。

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

- 读取本地会话生成 Markdown，跨代理恢复工作（fork --into）
- 按关键词跨项目、跨代理搜索会话并列出最近会话
- 支持 14 种代理（Claude Code、Codex、Cursor、Cline、Kimi 等）
- Devin 网页会话导入：API key 仅发送到 api.devin.ai 且不存储

## 适用场景

- 代理达到用量上限时，把当前会话一键移交到另一个代理继续
- 中途切换工具或捡起旧任务时，避免重新解释整个工作背景
- 在干净上下文中回顾过去会话的工作内容
- 为 shell 脚本与 CI 集成 fork 并处理其退出状态

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: `catchup` is a local-first CLI that hands off session context between AI coding agents. It reads a local session int
> L11: Works with **Claude Code**, **Codex**, **Copilot CLI**, **Cursor**, **Cline**, **Kimi**, **Antigravity**, **OpenCod

## 星数曲线

```mermaid
xychart-beta
    title "wilbeibi/catchup 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-21", "2026-11-26", "2026-12-05", "2026-12-06"]
    y-axis "stars" 78 --> 88
    line [79, 83, 84, 85, 86, 87]
```

2026-11-06 79 → 2026-12-06 87（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4fd86048a33a` · [字段定义](../../DATASET.md)*
