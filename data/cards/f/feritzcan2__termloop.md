# feritzcan2/termloop

⭐ 50 · Rust · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/feritzcan2/termloop) · [官网](https://termloop.ai) · 个人维护

**让编码 Agent 并行协作的 AI 终端工作区**

TermLoop 是一个跨平台桌面工作区，在同一界面中并行运行 Claude Code、Codex CLI 与普通终端。每个 Task 配独立 Git worktree 与分支，任务卡片展示状态与 PR；支持在 diff 行上写评注并回传给对应 Agent、通过 Ask To 让 Agent 互问第二意见、手机端查看并回复运行中的会话。通过 Tailscale 或 SSH 连接远程 Linux 服务器，后台守护进程持有终端会话。运行 Agent 会话需本机已安装并登录 Claude Code/Codex CLI，软件本身不代理模型流量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 并行：每个 Task 独立分支、worktree 与 PR
- Ask To 让 Agent 之间互问并回传结果
- 远程服务器经 Tailscale/SSH 接入，会话由后台守护进程保持
- 手机伴侣应用可查看实时终端并输入回复

## 适用场景

- 同时管理多个仓库任务的编码 Agent
- 在远程服务器上跑 Agent、从笔记本本地操作
- 多个 Agent 并行开发时避免分支互相冲突
- 手机上跟进长时间运行的 Agent 会话

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Run Claude Code, Codex, and terminals in one workspace, on this computer or any server.
> L24:  ⚡ Parallel agents Run Claude Code, Codex and plain terminals side by side, each in its own Task worktree.
> L32: TermLoop launches the Claude Code and Codex CLIs with your existing subscriptions and sign-ins. It does not proxy m

## 星数曲线

```mermaid
xychart-beta
    title "feritzcan2/termloop 星数(近 10 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-27", "2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 40 --> 51
    line [41, 42, 43, 44, 45, 46, 47, 49, 50, 50]
```

2026-11-21 41 → 2026-12-20 50（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `915fd94f097e` · [字段定义](../../DATASET.md)*
