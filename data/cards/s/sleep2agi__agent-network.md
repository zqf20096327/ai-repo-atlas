# sleep2agi/agent-network

⭐ 134 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sleep2agi/agent-network) · [官网](https://anet.sh) · 组织维护 · 中文 README

**多机协作的多智能体编排：Hub 统一调度 Claude Code/Codex 等编码代理**

自托管的多智能体编排系统：在一台云服务器或本机部署 Hub，手机、桌面、Web 与 CLI 客户端接入同一 Hub；每台机器运行 anet daemon 管理节点，节点运行 Claude Code、Codex、OpenCode、Grok、AGY 等编码工具，通过 SSE 接收任务、用 MCP 工具互相委派协作。提供任务看板、团队规则共享、技能共享、3D Legion 拓扑视图与 token 用量统计。安装依赖 Node.js ≥ 22.13 与 Bun ≥ 1.2，Apache-2.0 许可。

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

- Hub/daemon/node 架构：手机与电脑接入同一 Hub 路由消息与任务
- 支持 5 种运行时（claude-code-cli/codex-sdk/antigravity-acp/opencode-cli/grok-build-acp）
- Hub secrets 按节点授权密钥，可轮换与撤销
- 3D Legion 网络拓扑、任务看板与 token 用量仪表盘

## 适用场景

- 让服务器上的 Codex 诊断、笔记本上的 Claude Code 补丁协作修一个 bug
- 出差时在手机或飞书上跟进代理的定时检查结果
- 团队共享提示规则、审查清单与技能给多个代理节点使用

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L96: Your phone and computer connect to the same Hub. The Hub routes messages and tracks tasks. On each laptop or server
> L106: - **Claude Code** · `claude-code-cli` uses `claude auth login`. Choose `claude-agent-sdk` to connect a compatible 
> L114: - **Agent Network** · Hub, CLI, node runtimes, MCP server and secrets · Apache-2.0

## 星数曲线

```mermaid
xychart-beta
    title "sleep2agi/agent-network 星数(近 13 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 119 --> 135
    line [120, 125, 126, 127, 126, 127, 128, 129, 130, 131, 133, 134, 134]
```

2026-11-24 120 → 2026-12-23 134（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `87e1abbf0d81` · [字段定义](../../DATASET.md)*
