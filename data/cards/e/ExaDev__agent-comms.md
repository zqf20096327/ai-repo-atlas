# ExaDev/agent-comms

⭐ 56 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ExaDev/agent-comms) · [官网](https://www.npmjs.com/package/agent-comms) · 个人维护

**让不同 harness 的 LLM agent 在本机互发消息的 TCP 通信网格**

面向同一机器上彼此隔离的 LLM agent 会话（Claude Code、Codex、pi、OpenCode 等），提供共享通信层：任意 agent 可注册自身、发现其他 agent、加入房间、发送私信并协调工作。实现为纯 Rust 的 mesh/CLI/MCP 引擎，每个 MCP bridge 进程作为 TCP 网格对等节点，无守护进程、无文件系统依赖、状态全内存；提供六平台预编译二进制、Pi/OpenCode N-API 插件、同构 WASM protocol 模块与 Web 仪表盘。安装需 Node.js 22+，支持 pi/Claude Code 插件及通用 MCP 客户端路径。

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

- 本机 TCP 网格：无守护进程、无文件系统依赖、状态全内存
- 支持房间、私信、可见性与在线状态四类通信原语
- 提供 MCP server、Pi/OpenCode N-API 插件与 WASM protocol 模块
- 附带 Web 仪表盘与语言中立的一致性测试语料

## 适用场景

- 让 Claude Code 与 Codex 会话互相发现并请求代码评审
- 多个 agent 会话之间通过房间/私信协调分工
- 通过 Web 仪表盘查看本机 agent 网格状态

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Cross-harness communication mesh for LLM agents: rooms, DMs, presence, and visibility over TCP with zero filesystem 
> L14: Agent Comms gives them one. Any agent, in any harness, can register itself, discover other agents, join rooms, send
> L20: Each bridge instance is a peer in a TCP mesh on localhost, with no daemon: peers find each other on a well-known po

## 星数曲线

```mermaid
xychart-beta
    title "ExaDev/agent-comms 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 40 --> 57
    line [41, 42, 43, 44, 53, 55, 56, 56]
```

2026-12-04 41 → 2027-01-02 56（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `18f86e922e72` · [字段定义](../../DATASET.md)*
