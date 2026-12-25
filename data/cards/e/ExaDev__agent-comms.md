# ExaDev/agent-comms

⭐ 43 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ExaDev/agent-comms) · [官网](https://www.npmjs.com/package/agent-comms) · 组织维护

**为多 harness 的 LLM agent 提供跨工具通信网格**

一个纯 Rust 实现的 agent 通信网格：让同一台机器上运行于不同 harness（Claude Code、Codex、pi、OpenCode 等）的 LLM agent 互相注册、发现、加入房间、发送私信并协调工作。无守护进程、无文件系统依赖，各 bridge 进程通过 localhost 上的 TCP 网格互联，状态保存在内存中。提供 MCP server、Pi/OpenCode N-API 插件、同构 WASM protocol 模块与 Web 仪表盘，附带六个平台的预编译二进制。安装途径包括 pi 安装器、Claude Code 插件市场与通用 npx 自动配置。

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

- 跨 harness 的 agent 注册、发现、房间与私信机制
- 无守护进程的 localhost TCP 网格，状态全在内存
- MCP server 与 Pi/OpenCode N-API 插件两种宿主形态
- 同构 WASM protocol 模块与托管 Web 仪表盘

## 适用场景

- 让 Claude Code 会话与 Codex 等 agent 互相可见并协作
- 多 agent 在同一台机器上协调分工任务
- 通过 Web 仪表盘查看 agent 网格状态

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Cross-harness communication mesh for LLM agents: rooms, DMs, presence, and visibility over TCP with zero filesystem 
> L14: Agent Comms gives them one. Any agent, in any harness, can register itself, discover other agents, join rooms, send
> L20: Each bridge instance is a peer in a TCP mesh on localhost, with no daemon: peers find each other on a well-known po

## 星数曲线

```mermaid
xychart-beta
    title "ExaDev/agent-comms 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-06", "2026-12-10", "2026-12-25"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-26 40 → 2026-12-25 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `3f266fa5b034` · [字段定义](../../DATASET.md)*
