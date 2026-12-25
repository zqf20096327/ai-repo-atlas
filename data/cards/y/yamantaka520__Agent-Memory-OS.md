# yamantaka520/Agent-Memory-OS

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/yamantaka520/Agent-Memory-OS) · [官网](https://pypi.org/project/agent-memory-os/) · 个人维护

**面向 AI agent 团队的本地优先共享记忆引擎，带 ACL 与 MCP 服务**

以单个 SQLite 文件（FTS5）为存储的本地优先 agent 记忆系统：支持私有/agent/团队/项目/全局五级 ACL 硬门控、联想召回（memory_links 图）、跨节点联邦同步（含组织结构收敛与撤销传播）、token 预算化上下文包与记忆生命周期管理。核心零依赖、无需 LLM，语义向量召回由可选的 turbovec 侧车提供。提供 pip 安装、Docker 镜像、内置 Web 控制台与 CLI，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 团队/项目级硬 ACL，候选索引只返回 ID，内容经 ACL 门控重读
- 跨节点联邦同步含组织结构收敛与撤销传播（last-writer-wins + tombstones）
- 内置 MCP server 与 FastAPI Web 控制台，可作 extras 安装
- 核心无需 LLM：FTS5 + 可选 turbovec 向量召回（内置确定性哈希嵌入）

## 适用场景

- 多个 agent（Claude Code、Codex 等）共享一个记忆库且按团队/项目隔离
- 在本地离线运行 agent 记忆并按需与对等节点同步
- 为 agent 团队控制记忆的可见性、撤销与保留策略

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: A **local-first memory system for AI-agent teams** — not just giving one agent a memory, but a shared memory fabric
> L30: - **Local-first, zero-dependency core** — one SQLite file (FTS5), no server required. `pip install` and go.
> L41: - **Optional sidecars** — semantic vector candidates (turbovec), MCP server, and a FastAPI Web UI, all behind extra

## 星数曲线

```mermaid
xychart-beta
    title "yamantaka520/Agent-Memory-OS 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-09", "2026-12-10", "2026-12-23", "2026-12-25"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-03 10 → 2026-12-25 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `06cb5de6b992` · [字段定义](../../DATASET.md)*
