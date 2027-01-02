# zain-mirza-1060/claude-agent-swarm-orchestrator

⭐ 16 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/zain-mirza-1060/claude-agent-swarm-orchestrator) · 个人维护

**面向 Claude Code 开发者的多智能体集群编排平台**

将 Claude Code 扩展为多智能体开发平台，提供 CLI 与 MCP server 两个入口，按 mesh/层级/环形/星型拓扑生成并协调专用 agent 集群。内置 HNSW 向量记忆、强化学习任务路由与学习反馈回路，包含输入安全扫描、安全加固包、140+ 可复用技能库与领域插件（代码/测试/金融风险/法律合同）。TypeScript monorepo，约 20 个 scoped 包，需 Node.js >= 20；根 dev 脚本指向不存在的文件，可选依赖仅在可用时安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 mesh、层级、环形、星型四种 agent 集群拓扑
- MCP server 将编排能力以 MCP 工具形式暴露，支持多种 transport
- HNSW 向量记忆与强化学习路由构成学习反馈回路
- 140+ 可复用技能与 agent 定义，含 Claude Code 插件与市场清单

## 适用场景

- 在 Claude Code 中通过 MCP 直接调用多 agent 编排工具
- 将复杂开发任务拆分给多个专用 agent 协同完成
- 构建需要持久化向量记忆与任务路由的 agent 系统

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: Ruflo (formerly Claude Flow) turns Claude Code into a multi-agent development platform. It ships a CLI and an MCP s
> L24: - **MCP server and tools.** Orchestration capabilities are exposed as MCP tools over multiple transports (`v3/@clau
> L25: - **CLI.** The `claude-flow` command covers init, agents, swarms, hooks and memory (`bin/cli.js`, `v3/@claude-flow/

## 星数曲线

```mermaid
xychart-beta
    title "zain-mirza-1060/claude-agent-swarm-orchestrator 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 16
    line [12, 14, 15, 15]
```

2026-12-30 12 → 2027-01-02 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `feb33f322d6c` · [字段定义](../../DATASET.md)*
