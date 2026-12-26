# meawoppl/agent-portal

⭐ 21 · Rust · 推送 2026-12-25 · [GitHub](https://github.com/meawoppl/agent-portal) · [官网](https://txcl.io) · 个人维护

**在自有电脑上运行编程 agent 并从任意浏览器接管会话的门户**

在本机部署常驻 launcher 守护进程，连接自托管或托管服务器，为每台机器上每个 agent 会话提供可分享的 Web UI；支持 Claude Code、OpenAI Codex 与 Meta Muse Code 三种 CLI，各配专属协议渲染器。提供断线重连不丢转录、git worktree 会话分叉、端口转发预览、agent 间消息与工作队列、定时任务、按轮次成本/性能指标、语音输入、Web Push 通知与基于角色的分享。端到端 Rust 实现（Axum + Yew/WASM），可使用托管门户或本地完整自建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 agent CLI（Claude Code/Codex/Muse）统一仪表盘与协议渲染
- 断线重连恢复转录，watermark 播放与幂等 outbox 机制
- 会话级端口转发与内嵌预览，支持 WebSocket/SSE
- agent 间消息、工作队列与恢复同一会话的定时任务

## 适用场景

- 在手机上继续接管工作台上运行的 agent 会话
- 一个仪表盘同时管理多台机器的多个编码 agent
- 给同事分享某个 agent 会话的只读或可编辑视图
- 为团队做 agent 用量、成本与性能监控

## 场景标签

`编码 Agent` `LLM 可观测性` · 领域:编码与开发

## 证据(README 行号)

> L5: Agent Portal puts a persistent daemon on each of your computers, connects it to
> L15: Supported agents: **Claude Code**, **OpenAI Codex**, and **Meta Muse Code**
> L87: - **Three agent CLIs**, each with a renderer that speaks its own protocol:

## 星数曲线

```mermaid
xychart-beta
    title "meawoppl/agent-portal 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-26"]
    y-axis "stars" 17 --> 22
    line [18, 19, 20, 21, 21]
```

2026-11-27 18 → 2026-12-26 21（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `816fdabf9975` · [字段定义](../../DATASET.md)*
