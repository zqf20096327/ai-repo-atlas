# n2ns/n2n-nexus

⭐ 18 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/n2ns/n2n-nexus) · [官网](https://n2ns.com/projects/n2n-nexus) · 组织维护 · 中文 README

**为多 AI 编码助手提供本地 MCP 协调中枢的开发者工具**

n2n-nexus 是一个本地优先的 MCP 协调服务器：由常驻的 host 进程统一保存项目状态、会议、消息、任务、共享文档与资产（SQLite 存储），各 IDE 通过无状态 MCP 适配器接入同一 host。面向在多个 IDE、多台机器上同时使用多个 AI 编码助手的开发者与团队，支持助手间直接消息、多助手会议与共识记录、任务交接与项目清单同步，数据保留期可配置（会议 30 天、其余 7 天）。提供 Scoop/Homebrew/Releases 安装 host，npm 安装客户端，并带中文文档。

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

- 一个本地 host 服务多 IDE 的无状态 MCP 适配器，共享项目状态
- 助手间直接消息（消息经 hooks 唤醒会话并 reply）与多助手会议机制
- 会议、任务、共享文档、项目资产与拓扑查询等结构化工具集
- 数据本地存储于 SQLite，支持 Windows/WSL/SSH 多环境经 NEXUS_ENDPOINT 接入

## 适用场景

- 让 Claude Code、Codex 等多个助手在同一项目上互相消息与协作
- 跨 IDE、跨机器共享项目清单、决策与资产
- 组织多助手会议并保留决策与会议纪要
- 在助手间创建与交接任务并追踪结果

## 场景标签

`多智能体` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Local-first MCP coordination hub from N2NS Lab for multi-AI assistant collaboration across IDEs, machines, and proje
> L17: n2n-nexus is an open-source Model Context Protocol (MCP) coordination server for developers and teams who use multi
> L39: n2n-nexus gives AI assistants a shared coordination workspace. A long-running local host, `n2n-nexus-host`, owns pr

## 星数曲线

```mermaid
xychart-beta
    title "n2ns/n2n-nexus 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-27 17 → 2026-12-26 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `91e0407c9c46` · [字段定义](../../DATASET.md)*
