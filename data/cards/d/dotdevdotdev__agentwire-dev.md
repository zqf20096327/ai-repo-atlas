# dotdevdotdev/agentwire-dev

⭐ 23 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/dotdevdotdev/agentwire-dev) · [官网](https://agentwire.dev) · 个人维护

**给开发者批量运行与监督多个 Claude Code agent 的本地驾驶舱**

自托管的命令行工具：为每个 Claude Code 会话分配独立 tmux 会话，提供启动、列表、读取、输入与停止的 CLI；本地 Portal 页面实时查看并可代为批准权限提示；会话等待时以本地语音提醒；支持查看与清理各项目的 git worktree。要求 macOS 或 Linux、Python 3.10+、tmux、uv 与 Claude Code。会话默认运行在 Claude Code auto 模式下，无关闭权限检查的入口；Portal 仅监听 127.0.0.1 且需 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 Claude Code 会话对应独立 tmux 会话，CLI 统一管理
- 本地 Portal 实时查看会话并批准权限提示，带 token 访问控制
- 本地语音播报会话等待与权限请求
- 跨项目 git worktree 查看与安全清理

## 适用场景

- 同时跑多个 Claude Code 会话并快速定位需要人工介入的那个
- 在本地页面集中批准各 agent 的权限请求
- 批量清理开发完成后遗留的 git worktree

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Run several Claude Code sessions at once, and know which one needs you.
> L7: - **Sessions.** Each Claude Code session gets its own tmux session. Start, list, read, type into and stop them from 
> L16: You need macOS or Linux, Python 3.10+, tmux, uv and Claude Code. For worktree tidying, `gh` lets AgentWire recognis

## 星数曲线

```mermaid
xychart-beta
    title "dotdevdotdev/agentwire-dev 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-30 23 → 2026-12-29 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `01af41c9f670` · [字段定义](../../DATASET.md)*
