# yunhaoli24/codex-gateway

⭐ 40 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yunhaoli24/codex-gateway) · 个人维护

**自托管 Web 前端与 SSH 网关，浏览器中管理远程 Codex 会话**

基于 Nuxt 4.7/Vue 3 的自托管网关，通过 SSH 连接远程主机并管理官方 Codex app-server 守护进程，在浏览器中渲染对话、审批、文件变更、推理与子代理活动。每个账户独立管理主机、置顶与通知偏好；提供远程文件编辑、浏览器预览、CPU/GPU 监控、跨主机 tmux 任务监控与完成通知。协议基线为 Codex 0.179.0，Codex 为唯一已实现的 provider。会话状态以官方 app-server 为准，网关 SQLite 仅存账户配置。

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

- 浏览器中打开多台服务器上的 Codex 会话，SSH/RPC 生命周期按用户共享
- 远程主机指标监控：CPU/内存/网络/磁盘/GPU 利用率与进程归属
- 跨主机 tmux 监控，pane 退出或回到 shell 时推送通知
- 支持 password/私钥/ssh-agent/SOCKS 代理与 keyboard-interactive MFA 登录

## 适用场景

- 在浏览器中从任意设备管理多台远程主机上的 Codex 会话
- 监控远程主机上的长时间训练或推理任务并接收完成通知
- 在对话旁边直接查看 CPU/GPU 指标与手动 SSH 终端排障

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Codex Gateway is a web frontend and connection gateway for the official Codex app-server.
> L89: The stack is Nuxt 4.7 / Vue 3 / TypeScript, with Pinia for browser state, Dockview for workspace layout, TanStack V
> L17: Gateway connects to remote machines over SSH, manages the official Codex daemon, and renders conversations, approva

## 星数曲线

```mermaid
xychart-beta
    title "yunhaoli24/codex-gateway 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-26", "2027-01-02"]
    y-axis "stars" 39 --> 42
    line [40, 41, 40, 40]
```

2026-12-03 40 → 2027-01-02 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f148da6542e5` · [字段定义](../../DATASET.md)*
