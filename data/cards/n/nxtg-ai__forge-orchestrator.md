# nxtg-ai/forge-orchestrator

⭐ 169 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**为 Claude Code 提供多工具任务编排、文件锁与知识沉淀的 MCP 服务器**

单个 Rust 二进制，向 Claude Code 及以 Codex CLI、Antigravity CLI（agy）为任务运行器的 AI 编码工具提供共享编排基础设施：文件锁（任务声明所涉文件，claim 时检查重叠冲突）、知识库（决策/模式/经验自动分类并可检索）、依赖感知的任务图生成、漂移检测（需 openai brain）与 12 工具 MCP 服务器。状态存于 .forge/ 目录，无守护进程无数据库。提供 TUI 仪表盘与无头 CI 模式，另可作 Rust 库使用。当前为 alpha 阶段，接口可能变更，无 SLA。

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

- 任务级文件锁：claim 时按 .forge/state.json 检查文件重叠并拒绝冲突
- 12 工具 MCP 服务器，任何连接的 AI 客户端可创建/认领/完成任务
- 知识沉淀自动分类，跨会话可检索
- forge run 无头模式面向 CI/CD 自主执行

## 适用场景

- 多个 AI 编码工具共用同一仓库时避免相互覆盖改动
- 把规格说明自动分解为依赖感知的任务板并分派给不同工具
- 在 CI 中无头执行编排任务
- 跨会话沉淀和检索项目决策与经验

## 场景标签

`编码 Agent` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Orchestration for Claude Code on shared repos, with Codex CLI and Antigravity CLI (`agy`) as task runners — single
> L13: It adds file locking, knowledge capture, task planning, drift detection, and multi-tool orchestration to your devel
> L94: |MCP server|12 tools accessible by any connected AI tool via stdio, including `forge_create_task`|

## 星数曲线

```mermaid
xychart-beta
    title "nxtg-ai/forge-orchestrator 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-25", "2026-12-29"]
    y-axis "stars" 167 --> 170
    line [168, 169, 169]
```

2026-11-30 168 → 2026-12-29 169（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `e1f55fd42ee9` · [字段定义](../../DATASET.md)*
