# nxtg-ai/forge-orchestrator

⭐ 169 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**为 Claude Code 等多 AI 编码工具提供任务编排与文件锁的 MCP 服务器**

Rust 编写的单二进制编排器，面向在同一代码库上使用多个 AI 编码工具的场景：通过 MCP 服务器（12 个工具、stdio）向连接的 AI 客户端暴露共享状态，提供文件锁、任务规划、知识捕获（.forge/knowledge/ 自动分类与检索）与漂移检测。Codex CLI 与 Antigravity CLI 作为任务运行器接入。漂移检测需 openai brain，默认规则 brain 不评分。当前为 alpha 阶段，接口可能变更，无 SLA。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 12 工具的 MCP 服务器，任何连接的 AI 客户端可创建/认领/完成任务
- 基于 .forge/ 文件系统的任务文件锁，认领时检查重叠并拒绝冲突
- 知识飞轮：决策/模式/经验自动分类、可跨会话检索
- 单 Rust 二进制，无运行时依赖；另提供 forge_orchestrator Rust 库

## 适用场景

- 多个 AI 编码工具并行修改同一仓库时避免接口冲突
- 在 CI/CD 中用 forge run 无头执行任务
- 跨工具、跨会话沉淀团队决策与学习记录

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Orchestration for Claude Code on shared repos, with Codex CLI and Antigravity CLI (`agy`) as task runners — single
> L13: It adds file locking, knowledge capture, task planning, drift detection, and multi-tool orchestration to your devel
> L94: |MCP server|12 tools accessible by any connected AI tool via stdio, including `forge_create_task`|

## 星数曲线

```mermaid
xychart-beta
    title "nxtg-ai/forge-orchestrator 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 167 --> 170
    line [168, 169, 169]
```

2026-11-27 168 → 2026-12-26 169（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `922e33f86cd1` · [字段定义](../../DATASET.md)*
