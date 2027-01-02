# sleep2agi/agent-network

⭐ 139 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/sleep2agi/agent-network) · [官网](https://anet.sh) · 组织维护 · 中文 README

**自托管多智能体编排：把多台机器上的编码 agent 连成协作网络**

Agent Network（ANet）通过一个 Hub 将运行在不同机器与系统上的 Codex、Claude Code、OpenCode、Grok 等 agent 接入同一私有网络，把任务路由到对应机器并回收结果；提供桌面/移动端应用、任务看板、语音通话、团队规则、密钥管理与 3D 拓扑仪表盘。自托管路径需 Node.js ≥ 22.13 与 Bun 运行时，Hub 可部署在云服务器或本地；App 部分为 MIT 许可，Hub/CLI/Dashboard 为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hub 将任务路由到运行编码工具的机器并回传结果，节点经 SSE 接收任务、经 MCP 工具协作
- 桌面、移动、Web 与 CLI 多端接入，支持语音通话与任务确认发送
- 共享订阅复用：节点登录 Codex/Claude Code/AGY 账号复用现有配额
- 3D Legion 仪表盘展示网络拓扑、token 用量与任务看板

## 适用场景

- 让分布在不同电脑上的 Claude Code、Codex 分工处理同一个任务
- 通过手机向团队 agent 派发和跟进开发任务
- 在企业内自托管 Hub 管理多 agent 的密钥、权限与审计

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Agent Network (ANet)** connects your team with Codex, Claude Code, AGY and OpenCode in one private network across 
> L124: On each machine, `anet daemon` starts and stops nodes. Nodes receive tasks over SSE and coordinate through MCP too
> L142: - **Agent Network** · Hub, CLI, node runtimes, MCP server, org OKRs and secrets · Apache-2.0

## 星数曲线

```mermaid
xychart-beta
    title "sleep2agi/agent-network 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 125 --> 140
    line [126, 127, 128, 129, 130, 131, 133, 134, 136, 137, 139, 139]
```

2026-12-04 126 → 2027-01-02 139（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `6be7c8b6827a` · [字段定义](../../DATASET.md)*
