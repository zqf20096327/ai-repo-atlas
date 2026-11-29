# nxtg-ai/forge-orchestrator

⭐ 168 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**为 Claude Code 等多 AI 编码工具提供任务编排与文件锁的 MCP 服务器**

单个 Rust 二进制的 MCP 服务器，面向在同一仓库上使用多个 AI 编码工具的开发者：提供文件锁定、知识沉淀、任务规划、漂移检测与跨工具编排，状态存储在项目的 .forge/ 目录。通过 12 个 MCP 工具向任何接入的 AI 客户端暴露编排状态；Claude Code 走 MCP stdio，Codex CLI 与 Antigravity CLI 作为文件系统约定的任务运行器。提供 TUI 面板与 forge run 无头模式用于 CI。漂移检测需 openai brain；锁无超时且自主运行模式不检查重叠。当前为 alpha 阶段，接口可能变更。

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

- 任务声明所触及文件的锁定机制，MCP claim 时检查冲突
- 知识沉淀：决策/模式/经验自动分类并可跨会话搜索
- forge plan --generate 从规格生成依赖感知的任务图
- 12 工具 MCP 服务器 + TUI 面板 + CI 无头模式

## 适用场景

- 多个 AI 编码工具（Claude Code、Codex CLI）共同修改同一仓库时避免相互覆盖
- 在 CI 中以无头模式执行编排任务
- 在多个工具和会话之间沉淀与检索项目决策与经验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **Orchestration for Claude Code on shared repos, with Codex CLI and Antigravity CLI (`agy`) as task runners — single
> L13: It adds file locking, knowledge capture, task planning, drift detection, and multi-tool orchestration to your devel

## 星数曲线

```mermaid
xychart-beta
    title "nxtg-ai/forge-orchestrator 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-20", "2026-11-22", "2026-11-29"]
    y-axis "stars" 161 --> 169
    line [162, 163, 162, 165, 166, 167, 168, 168]
```

2026-10-27 162 → 2026-11-29 168（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `0fbec11d9bf4` · [字段定义](../../DATASET.md)*
