# leondavi/pluto

⭐ 18 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/leondavi/pluto) · [官网](https://leondavi.github.io/pluto/) · 个人维护

**为 AI agent 团队提供分布式协调运行时：锁、租约、消息与持久任务**

运行于 Erlang/OTP 的协调服务器，面向以团队方式工作的 LLM agent：提供带 TTL 租约的读写锁、单调 fencing token、心跳回收、死锁检测、点对点/广播/主题消息、agent 注册表，以及 PlutoSmartTasks 持久任务（服务端托管 agent 启动的进程，任务可跨会话存活并移交）。所有原语以工具调用形式暴露，agent 经 MCP、PTY、pst 或 Python SDK/TCP/HTTP 接入。依赖 Erlang/OTP 与 Python 3.10+，以研究实验性质提供（as-is 免责声明）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带 FIFO 公平性与 TTL 租约的读写锁，fencing token 拒绝过期写入
- 心跳回收失联 agent 锁，死锁检测通过选牺牲者打破循环等待
- PlutoSmartTasks 将 agent 启动的进程转为持久任务，可移交与跨会话存活
- 时间戳事件日志记录全部操作，用于多 agent 行为研究

## 适用场景

- 多个 AI agent 编辑同一仓库或共享机器时避免并发冲突
- 长时间运行的 agent 任务在会话结束后继续托管并可移交队友
- 以事件日志为依据研究多 agent 协作行为

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The coordination runtime for teams of AI agents.
> L23: LLM agents now work in teams: they edit the same repository, run jobs on the same machine and hand work to each oth
> L36:  Pluto architecture: agents connect through MCP, PTY, pst or the SDK to the Pluto server, which runs the coordinati

## 星数曲线

```mermaid
xychart-beta
    title "leondavi/pluto 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-06", "2026-12-21"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-22 17 → 2026-12-21 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `af754568fd56` · [字段定义](../../DATASET.md)*
