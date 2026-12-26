# condrdev/condr

⭐ 65 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/condrdev/condr) · [官网](https://condr.dev) · 个人维护 · 中文 README

**多编码代理的统一工作区：断线不中断，随时接续**

由 Server（后台托管终端进程与 agent 状态）和 Client（原生桌面端）两部分组成，可在同一窗口并排运行 Claude Code、Codex 及任意命令行程序，覆盖本机与远程服务器。提供 SSH、P2P（NAT 穿洞/加密中继）、Direct（Noise_IKpsk2 端到端加密）三种远程连接方式，支持 git worktree 隔离、agent 完成通知、agent 自主创建窗格与互相协作，基于 Ghostty 终端内核与 Rust 编写，另有 iOS/Android 移动端（早期预览）可远程读取与回复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Server 持续托管 agent 状态与终端进程，关闭窗口或断网后任务继续
- 内置 SSH、零配置 P2P（NAT 穿透）与 Direct 直连三种远程接入
- agent 可自主创建窗格、分配任务、跨厂商调用其他 agent 组成 Team
- 为每个 agent 提供独立 git worktree，含文件复制、启动脚本与清理

## 适用场景

- 在同一窗口同时管理多个本地与远程编码代理
- 在远程服务器上运行长任务，关机断网后回来接着用
- 用手机随时随地查看和回复正在运行的 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: Condr is a lightweight app built for running many agents together and managing their terminals. Run Claude Code, Co
> L22: - **Server**: a service that stays running in the background. It hosts every terminal process and every agent's sta
> L23: - **Client**: a fast, native desktop app. It's a view you can attach at any time, and it connects to and manages se

## 星数曲线

```mermaid
xychart-beta
    title "condrdev/condr 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 8 --> 70
    line [13, 17, 18, 19, 27, 61, 65]
```

2026-11-27 13 → 2026-12-26 65（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `18f623ca6942` · [字段定义](../../DATASET.md)*
