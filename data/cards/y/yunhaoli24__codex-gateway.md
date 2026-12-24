# yunhaoli24/codex-gateway

⭐ 41 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/yunhaoli24/codex-gateway) · 个人维护 · 中文 README

**自托管 Web 前端与 SSH 网关，浏览器管理远程 Codex 会话**

基于 Nuxt/Vue 的自托管网关：通过 SSH 连接远程机器，下载并管理官方 Codex app-server 守护进程，在浏览器中渲染对话、审批、文件改动、推理与子代理活动。每个账户管理自己的主机、置顶与通知配置，支持多标签共享 SSH/RPC 生命周期、浏览器重载后恢复线程状态、跨主机 tmux 监控与 CPU/GPU 指标查看。协议基线为 Codex 0.179.0，Codex 为唯一已实现的 provider，需远程主机运行 Linux/macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器多标签共享每用户/主机的 SSH 与 RPC 生命周期
- 自动下载校验官方 Codex 独立归档并通过 SFTP 升级，无需远程 Node/npm
- 跨主机 tmux 监控与 pane 退出/恢复的浏览器及 Bark 通知
- 可停靠 IDE 式工作区：Agent、文件、终端、浏览器、子代理面板

## 适用场景

- 在浏览器中打开多台服务器上的 Codex 会话
- 远程查看与干预长时间运行的训练/推理任务
- 监控远程主机的 CPU、内存、GPU 与磁盘指标
- 在代理循环旁直接开 SSH 终端检查远程环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Codex Gateway is a web frontend and connection gateway for the official Codex app-server.
> L17: Gateway connects to remote machines over SSH, manages the official Codex daemon, and renders conversations, approva
> L89: The stack is Nuxt 4.7 / Vue 3 / TypeScript, with Pinia for browser state, Dockview for workspace layout, TanStack V

## 星数曲线

```mermaid
xychart-beta
    title "yunhaoli24/codex-gateway 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-28", "2026-12-22", "2026-12-24"]
    y-axis "stars" 37 --> 42
    line [38, 39, 40, 41, 41]
```

2026-11-25 38 → 2026-12-24 41（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `301e17362572` · [字段定义](../../DATASET.md)*
