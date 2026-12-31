# condrdev/condr

⭐ 110 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/condrdev/condr) · [官网](https://condr.dev) · 组织维护 · 中文 README

**多编码 agent 的统一终端工作区：本地远程一个窗口管理**

Condr 是用于同时运行多个编码 agent 并管理其终端的工作区应用。Server 后台进程承载终端与 agent 状态，断开窗口或网络后任务继续运行，可随时重连恢复；Client 为 Rust 编写的原生桌面端，一个窗口连接并管理多台 Server。支持 SSH、P2P NAT 穿透、直连三种远程方式，内嵌 git worktree 管理、agent 间任务分发与状态栏通知，并提供 iOS/Android 移动端管理应用。桌面版支持 macOS/Windows/Linux，另有 Headless Server 命令行安装。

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

- Server/Client 分离：后台常驻，断线后任务继续并可重连恢复
- 内置 SSH、零配置 P2P NAT 穿透与直连三种远程接入方式
- 每个 agent 独立 git worktree，自动复制忽略文件并运行 setup
- 移动端 App 可远程查看和回复任意终端面板

## 适用场景

- 在远程服务器上运行长时间编码任务，本地断开不中断
- 一个窗口同时管理本地和远程的多个 agent 终端
- 让多个 agent 分工协作并互相传递任务

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: Condr is a lightweight app built for running many agents together and managing their terminals. Run Claude Code, Co
> L22: - **Server**: a service that stays running in the background. It hosts every terminal process and every agent's sta
> L23: - **Client**: a fast, native desktop app. It's a view you can attach at any time, and it connects to and manages se

## 星数曲线

```mermaid
xychart-beta
    title "condrdev/condr 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 119
    line [13, 17, 18, 19, 27, 61, 65, 70, 81, 105, 110]
```

2026-12-02 13 → 2026-12-31 110（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8da7e1a96121` · [字段定义](../../DATASET.md)*
