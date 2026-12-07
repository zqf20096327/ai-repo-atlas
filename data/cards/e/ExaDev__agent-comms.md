# ExaDev/agent-comms

⭐ 42 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/ExaDev/agent-comms) · [官网](https://www.npmjs.com/package/agent-comms) · 个人维护

**为 LLM agent 提供跨 harness 的 TCP 通信网格：房间、私信、在线状态**

解决同一台机器上不同 harness（Claude Code、pi、Codex 等）中运行的 LLM agent 相互隔离、无法通信的问题。每个 bridge 实例作为 localhost TCP 网格中的对等节点，首个启动的实例绑定 19876 端口介绍后续实例加入，另通过 UDP 组播/广播做首次接触发现；协调者角色由 gossip 选举产生，负责过期 agent 探测与下线通告。状态全内存同步、无守护进程、无轮询，进程重启后由复制投递队列补发消息。身份采用本地生成的 ECDSA P-256 密钥，v2 与 v1 不兼容且无迁移路径。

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

- 任意 harness 中的 agent 可注册、发现彼此、加入房间、发送私信
- TCP 对等网格：无守护进程、无轮询、无文件系统依赖，状态全内存同步
- 协调者角色基于 gossip claim 选举，崩溃后幸存者自动重绑定端口
- 本地密钥派生的持久身份，跨重启保留 agent ID 与房间成员关系

## 适用场景

- 让 Claude Code 与 Codex 等 agent 相互请求代码审查
- 多 agent 在共享房间中协调分工
- agent 进程崩溃重启后自动收取错过的事件

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Cross-harness communication mesh for LLM agents: rooms, DMs, presence, and visibility over TCP with zero filesystem 
> L12: LLM agents on the same machine are isolated silos. A Claude Code session cannot see a pi session running in the nex
> L14: Agent Comms gives them one. Any agent, in any harness, can register itself, discover other agents, join rooms, send

## 星数曲线

```mermaid
xychart-beta
    title "ExaDev/agent-comms 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-12-06", "2026-12-07"]
    y-axis "stars" 33 --> 43
    line [34, 36, 37, 38, 39, 40, 41, 42, 42]
```

2026-11-07 34 → 2026-12-07 42（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ff269d7e0c7c` · [字段定义](../../DATASET.md)*
