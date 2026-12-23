# ExaDev/agent-comms

⭐ 43 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ExaDev/agent-comms) · [官网](https://www.npmjs.com/package/agent-comms) · 个人维护

**为多 LLM agent 提供跨 harness 的本地 TCP 通信网格**

纯 Rust 实现的 agent 间通信网格：让同一台机器上不同 harness（Claude Code、pi、Codex、OpenCode）中的 agent 能互相注册、发现、加入房间、发私信并协调工作。每个 bridge 实例作为 TCP mesh 上的对等节点，通过知名端口与 UDP beacon 完成首次接触发现，状态全内存同步，无守护进程、无文件系统依赖、无轮询；协调者角色由 gossip 选举产生并带故障转移。提供 MCP server、Pi/OpenCode N-API 插件、同构 WASM protocol 模块与 web dashboard，密钥持久化采用类 SSH 的本地信任模型。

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

- TCP 网格上的 agent 注册、发现、房间与私信、在线状态
- 无守护进程/无文件系统/无轮询的内存态 mesh，投递队列支持离线补投
- gossip 选举的协调者角色与崩溃后端口竞争重绑机制
- MCP server、Pi/OpenCode N-API 插件、WASM protocol 模块与 web dashboard

## 适用场景

- 让 Claude Code 与 pi/Codex 会话之间互发消息、互相审查工作
- 在一台机器上协调多个 harness 中的 agent 分工
- agent 重启后自动补收离线期间累积的消息

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: Cross-harness communication mesh for LLM agents: rooms, DMs, presence, and visibility over TCP with zero filesystem 
> L12: LLM agents on the same machine are isolated silos. A Claude Code session cannot see a pi session running in the nex
> L14: Agent Comms gives them one. Any agent, in any harness, can register itself, discover other agents, join rooms, send

## 星数曲线

```mermaid
xychart-beta
    title "ExaDev/agent-comms 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-06", "2026-12-10", "2026-12-23"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-11-24 40 → 2026-12-23 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `df65c58e77c4` · [字段定义](../../DATASET.md)*
