# clayrune-io/clayrune

⭐ 23 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/clayrune-io/clayrune) · [官网](https://clayrune.io) · 个人维护

**为多项目 Claude Code agent 提供统一看板与调度的本地控制台**

以 Flask 单进程 + JSON 文件实现的本地 dashboard，覆盖已有的 Claude Code 会话：多项目同一块板、agent 命名与等待状态标记、调度器（一次/每日/间隔/cron）、跨会话长期记忆与项目账本、git worktree 隔离、GitHub Issues 双向同步、token 与成本统计。依赖用户已登录的 Claude CLI（非 API）。提供 Windows/macOS/Linux 安装脚本与手机 App 远程接入，MIT 许可，每日一次匿名安装统计 ping 可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多项目多 agent 统一看板，等待回复的 agent 标记 NEEDS YOU
- 调度器与 Standing briefs 支持无人值守运行，PreToolUse hook 拦截指定不可逆命令
- 跨会话长期记忆、教训记录与项目账本注入上下文
- Claude Code 一等支持，另可接 Gemini、Codex、Aider、OpenCode、Goose

## 适用场景

- 同时管理多个项目的 Claude Code agent 会话
- 让 agent 按计划无人值守运行并在需要时通知我
- 手机远程查看与介入正在运行的 agent 任务

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: Clayrune is a dashboard over the Claude Code sessions you already run. Every
> L133: It doesn't replace Claude Code, it runs it. Claude Code is the engine and this
> L216: Flask on the back, plain JS on the front with no build step, JSON files on disk

## 星数曲线

```mermaid
xychart-beta
    title "clayrune-io/clayrune 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-17", "2026-12-18", "2026-12-30"]
    y-axis "stars" 17 --> 24
    line [18, 22, 23, 23]
```

2026-12-01 18 → 2026-12-30 23（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `f105b6b0d50d` · [字段定义](../../DATASET.md)*
