# cohexa-ai/agent-coherence

⭐ 16 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/cohexa-ai/agent-coherence) · [官网](https://agent-coherence.dev/) · 组织维护

**为共享文件与记忆的 AI agent 提供并发控制与过期写保护**

开源的 agent 并发控制库：当多个 agent 在同一台机器上共享计划、文件与记忆时，commit_if_basis() 在检测到所依赖输入变化后扣留写入，并逐一指明失效的输入。提供 Python 的 CoherentVolume 接口、13 个工具的 stale-write-guard-fs MCP 服务器以及 Claude Code 插件；底层用 MESI 式失效与乐观并发控制（OCC），CI 模型检验 10 个 TLA+ 规约。当前为开源 alpha，限单机，需 Python 3.11+，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- commit_if_basis() 依据变更输入扣留过期写入
- 三种使用形式：Python 库、13 工具 MCP 服务器、Claude Code 插件
- MESI 式失效 + 乐观并发控制，10 个 TLA+ 规约经 CI 模型检验
- 无需 API key，本地运行

## 适用场景

- 多个 agent 共享同一份计划/审批文件时防止基于过期内容行动
- 为本地 agent 文件写入加一致性防护
- 调试与复现 agent 竞态写场景（附示例）

## 场景标签

`Agent 记忆` `多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: **agent-coherence is open-source concurrency control for AI agents that share files, plans and memory on the same ma
> L14: Use Python (`CoherentVolume`), the 13-tool `stale-write-guard-fs` MCP server or the Claude Code plugin. Framework a
> L50: The coordinator runs on one machine and uses MESI-style invalidation and optimistic concurrency control (OCC). CI m

## 星数曲线

```mermaid
xychart-beta
    title "cohexa-ai/agent-coherence 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-17", "2026-12-29"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-11-30 15 → 2026-12-29 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `61e44f86a728` · [字段定义](../../DATASET.md)*
