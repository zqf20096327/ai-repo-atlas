# devcristianlopez/lemoria-agents

⭐ 17 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/devcristianlopez/lemoria-agents) · [官网](https://agents.lemoria.org/) · 个人维护

**连接 OpenCode 与 Lemoria 记忆平台的 Agent/skill 安装包**

Python 包，安装 8 个 OpenCode agent（1 个编排器 + 7 个子 agent）、8 个按任务加载的 skill，并通过远程 MCP 接入 Lemoria 平台的持久化记忆（13 个 memory_* 工具），实现跨会话、机器与项目共享记忆。提供 11 步 SDD 开发流程、人类审批决策机制、opencode 会话/token/成本遥测 CLI，支持全局或按项目两种安装模式。不含本地服务端与数据库，记忆服务由 Lemoria 平台另行提供，需 API key。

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

- 8 个 OpenCode agent 与 8 个任务 skill，编排器负责召回、规划与委派
- 经远程 MCP 共享 13 个记忆工具（context/search/store/decide 等）
- 决策需人类审批，agent 提议、人员确认
- lemoria usage/budget 读取 opencode.db 输出会话、token 与成本遥测

## 适用场景

- 在多个项目与机器间共享 agent 的项目决策与上下文记忆
- 用 OpenCode 的多 agent 编排流程做规范驱动的功能开发
- 统计各 agent/模型的 token 用量与成本预算

## 场景标签

`多智能体` `Agent 框架` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Lemoria Agents** es el paquete que conecta OpenCode con la memoria persistente de
> L14: Lemoria. Instala ocho agentes, ocho skills y un MCP remoto; no guarda memoria por
> L25: |**MCP**|Puente entre los agentes y la memoria|`mcp.lemoria.org/mcp`|

## 星数曲线

```mermaid
xychart-beta
    title "devcristianlopez/lemoria-agents 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-09 17 → 2026-12-11 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6279b9f71fdc` · [字段定义](../../DATASET.md)*
