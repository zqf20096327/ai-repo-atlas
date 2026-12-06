# yunhaoli24/codex-gateway

⭐ 40 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/yunhaoli24/codex-gateway) · 个人维护 · 中文 README

**为官方 Codex app-server 提供自托管 Web 前端与 SSH 网关**

用 Nuxt/Vue 构建的自托管网关：通过 SSH 连接远程主机，下载并管理官方 Codex app-server 守护进程，在浏览器中渲染会话、审批、文件改动、推理、工具与子代理活动。每个账户独立管理主机、固定会话与通知偏好；提供跨主机 tmux 监控、CPU/内存/GPU 指标、浏览器与 Bark 完成通知。线程状态以官方 app-server 为唯一事实源，协议基线锁定 Codex 0.170.0。支持 Linux/macOS x64/arm64 远程目标，远程端无需 Node/npm。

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

- SSH 连接远程主机并管理官方 Codex 守护进程的生命周期
- 浏览器工作台渲染 agent 循环：审批、流式 diff、MCP/工具调用、子代理面板
- 跨主机 tmux 监控与 CPU/内存/网络/磁盘/GPU 指标流
- MFA 主机经键盘交互认证检测，支持断线恢复与会话固定同步

## 适用场景

- 在浏览器中从任意服务器打开 Codex 会话
- 集中管理多台 SSH 主机上的 Codex 线程与项目
- 监控远程主机上长时间运行的训练/推理任务并接收完成通知
- 在 agent 工作台旁直接打开 SSH 终端排查远程环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Codex Gateway is a web frontend and connection gateway for the official Codex app-server.
> L89: The stack is Nuxt 4.6 / Vue 3 / TypeScript, with Pinia for browser state, Dockview for workspace layout, TanStack V
> L135: - **Codex runtime management**: standalone installation, resumable SFTP upgrades, official daemon lifecycle manage

## 星数曲线

```mermaid
xychart-beta
    title "yunhaoli24/codex-gateway 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-26", "2026-11-28", "2026-12-06"]
    y-axis "stars" 32 --> 41
    line [33, 36, 37, 38, 39, 40, 40]
```

2026-11-06 33 → 2026-12-06 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `4551e7a570dd` · [字段定义](../../DATASET.md)*
