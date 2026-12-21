# dspv/caprock

⭐ 68 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/dspv/caprock) · [官网](https://caprock.dev) · 个人维护

**让开发者在一处运行并跟踪多个编码 agent 的桌面应用**

Caprock 是一个 Apache-2.0 许可的开源桌面应用，支持 macOS、Windows 和 Linux，用于在同一界面内运行和跟踪 Claude Code、Codex、OpenCode、Gemini CLI 等编码 agent 会话。机制包括：每个 agent 独立终端标签页与 git worktree 隔离、待审批权限提示置顶并可通过手机端远程批准（端到端加密中继）、按仓库统计 API 牌价成本与订阅计划限额预警、PR 从 agent 到发布的检查与花费跟踪（Fix CI with agent）、会话历史持久化检索、caprock mcp 只读接口。本地运行，无账号与遥测；另有 Caprock Teams 供 5 人以下免费团队使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行运行：独立终端标签、分屏与 per-project git worktree
- 成本与限额跟踪：按仓库按 API 牌价估算花费，计划限额到期前预警
- PR 流水线：显示每个检查与 agent 花费，支持 Fix CI with agent
- 手机配对与 Telegram 通知，可远程批准 agent 的命令请求

## 适用场景

- 同时运行多个编码 agent 并统一查看谁在等我审批
- 按仓库跟踪 agent 花费并避免触顶订阅计划限额
- 在手机上远程回复 agent 的权限请求
- 保留并检索超过 Claude Code 30 天清理窗口的会话记录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L151: > **TL;DR:** Caprock is a free, open-source desktop app that brings Claude Code, Codex, OpenCode and Gemini CLI se
> L156: Caprock is a free, open-source (Apache-2.0) desktop app for macOS, Windows and Linux that runs and tracks
> L7: Works with **Claude Code, Codex, OpenCode, Gemini CLI, Cursor** and more.

## 星数曲线

```mermaid
xychart-beta
    title "dspv/caprock 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 49 --> 69
    line [50, 51, 53, 54, 57, 56, 59, 63, 64, 65, 66, 67, 68, 68]
```

2026-11-22 50 → 2026-12-21 68（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `3c781c66211c` · [字段定义](../../DATASET.md)*
