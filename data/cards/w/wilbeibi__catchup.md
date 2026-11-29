# wilbeibi/catchup

⭐ 85 · Go · MIT · 推送 2026-11-22 · [GitHub](https://github.com/wilbeibi/catchup) · [官网](https://catchup.pages.dev/) · 个人维护

**本地优先 CLI：在编码 Agent 间交接并恢复会话上下文**

catchup 是一个本地优先的 CLI 工具，用于在 AI 编码 Agent 之间交接会话上下文：将本地会话读取为 Markdown，支持 catchup fork 在同一或另一 Agent 中恢复工作（如把 Claude Code 会话交给 Codex），并提供关键词搜索历史会话、配额到达前交接、状态栏配额显示等能力。面向使用多个编码 Agent 的开发者。支持 14 个 Agent，其中部分工具仅支持读取交接、不支持原生启动；Devin 通过 API key 导入 web 会话。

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

- catchup fork --into 可将一个 Agent 的会话交接给另一 Agent
- 关键词搜索跨项目跨 Agent 的历史会话（catchup -q / --list）
- 支持 14 个编码 Agent 的会话读取与交接
- 配额可见性：状态栏显示与可选的 Codex 回合结束提醒

## 适用场景

- Claude Code 用量达到上限时，一条命令把会话交给 Codex 继续
- 中途切换工具或拾起较早工作时，不再重复解释任务背景
- 生成一份干净的会话记录留存发生了什么

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: `catchup` is a local-first CLI that hands off session context between AI coding agents. It reads a local session int
> L11: Works with **Claude Code**, **Codex**, **Copilot CLI**, **Cursor**, **Cline**, **Kimi**, **Antigravity**, **OpenCod

## 星数曲线

```mermaid
xychart-beta
    title "wilbeibi/catchup 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-26", "2026-11-29"]
    y-axis "stars" 78 --> 86
    line [79, 80, 81, 79, 83, 84, 85, 85]
```

2026-10-27 79 → 2026-11-29 85（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ac9067ca7c39` · [字段定义](../../DATASET.md)*
