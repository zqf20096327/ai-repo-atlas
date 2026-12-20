# sleep2agi/agent-network

⭐ 131 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/sleep2agi/agent-network) · [官网](https://anet.sh) · 组织维护 · 中文 README

**自托管多智能体编排平台：统一调度多台机器上的编码 Agent**

通过自托管 Hub 与各机器上的 anet daemon 编排 Claude Code、Codex、AGY、OpenCode、Grok 等编码工具节点：Hub 负责消息路由与任务跟踪，节点经 SSE 接收任务、用 MCP 工具协作。提供 CLI、桌面/移动/Web 客户端、任务看板、共享团队规则、Hub secrets 管理与 3D 拓扑视图，支持从手机远程派发任务并经 Feishu 跟进。安装需 Node.js ≥ 22.13 与 Bun ≥ 1.2，含 Apache-2.0 与 MIT 双仓库生态。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Hub+daemon 架构跨机器编排 Claude Code/Codex/OpenCode/Grok 节点
- 桌面、移动、Web 与 CLI 四种客户端接入同一 Hub
- Hub secrets、共享 team rules 与 Skills Hub 团队协作机制
- 任务看板、模型设置与 3D Legion 网络拓扑视图

## 适用场景

- 在手机上向多台机器的编码 Agent 派发和跟进任务
- 让不同机器上的多个编码工具在同一会话中协作修 bug
- 团队集中管理 Agent 的密钥、规则与技能共享

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L96: Your phone and computer connect to the same Hub. The Hub routes messages and tracks tasks. On each laptop or server
> L106: - **Claude Code** · `claude-code-cli` uses `claude auth login`. Choose `claude-agent-sdk` to connect a compatible 

## 星数曲线

```mermaid
xychart-beta
    title "sleep2agi/agent-network 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 119 --> 132
    line [121, 120, 125, 126, 127, 126, 127, 128, 129, 130, 131, 131]
```

2026-11-21 121 → 2026-12-20 131（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `a72673afb470` · [字段定义](../../DATASET.md)*
