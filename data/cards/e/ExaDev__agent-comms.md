# ExaDev/agent-comms

⭐ 43 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ExaDev/agent-comms) · [官网](https://www.npmjs.com/package/agent-comms) · 个人维护

**为同机多个 LLM agent 提供房间、私信与在线状态的 TCP 通信网格**

同一台机器上不同 harness（如 Claude Code、pi、Codex）中的 agent 相互隔离，该项目提供一个共享通信层：agent 可注册自身、发现其他 agent、加入房间、发送私信并协调工作。实现上每个 MCP bridge 实例作为 localhost TCP 网格的节点，无守护进程、无轮询、状态全内存同步；首次实例绑定知名端口 19876，另经 UDP 组播/广播做首次接触发现；协调者角色由 gossip claim 选举，进程崩溃后离线事件经复制投递队列重放。v2 与 v1 在线路协议与身份上完全不兼容。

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

- rooms、DM、presence、visibility 语义，跑在 localhost TCP 网格上，零文件系统依赖
- UDP 组播/广播首次接触发现，无汇聚点即可成网与自愈
- gossip claim 选举协调者，负责 stale-agent PID 探测与离线通告
- ECDSA P-256 本地密钥派生身份，密钥持久化、网格状态仅内存

## 适用场景

- 让同机不同 harness 中的 agent 互相发现并协作
- 让一个 agent 请求另一个 agent 复审其工作
- 多 agent 之间实时收发消息而不引入守护进程或轮询

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Cross-harness communication mesh for LLM agents: rooms, DMs, presence, and visibility over TCP with zero filesystem 
> L14: Agent Comms gives them one. Any agent, in any harness, can register itself, discover other agents, join rooms, send
> L20: Each bridge instance is a peer in a TCP mesh on localhost. The first instance to start binds the well-known port (1

## 星数曲线

```mermaid
xychart-beta
    title "ExaDev/agent-comms 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-27", "2026-12-06", "2026-12-10", "2026-12-19"]
    y-axis "stars" 37 --> 44
    line [38, 39, 40, 41, 42, 43, 43]
```

2026-11-20 38 → 2026-12-19 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aa8935f38fba` · [字段定义](../../DATASET.md)*
