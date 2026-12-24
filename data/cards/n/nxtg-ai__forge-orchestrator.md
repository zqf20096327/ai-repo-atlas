# nxtg-ai/forge-orchestrator

⭐ 168 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nxtg-ai/forge-orchestrator) · [官网](https://forge.nxtg.ai) · 组织维护

**为 Claude Code 等多 AI 编码工具提供任务编排、文件锁与知识沉淀的 MCP 服务器**

单个 Rust 二进制（无运行时依赖），面向在同一代码仓库上使用多个 AI 编码工具的开发者：通过 12 个 MCP 工具暴露共享编排状态，提供文件锁定（任务声明所触文件，重叠则拒绝认领）、知识库自动分类与跨会话检索、从规格生成依赖感知的任务图、对照 SPEC.md 的漂移检测（需 openai brain）、TUI 面板与面向 CI 的 headless 模式。Claude Code 经 MCP stdio 接入，Codex CLI 与 Antigravity CLI（agy）作为任务运行器。Alpha 阶段，接口可能变更，无 SLA；文件锁不阻止写入且无超时机制。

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

- 12 工具 MCP 服务器经 stdio 向任意接入的 AI 客户端暴露编排状态
- 任务级文件锁定与跨工具共享任务板
- 知识库按类别自动分类并支持跨会话检索
- 单 Rust 二进制、无运行时依赖，支持 headless 模式跑 CI

## 适用场景

- 多个 AI 编码工具同时改同一仓库时避免互相覆盖
- 为规格文档自动生成依赖感知的任务计划
- 沉淀各次会话中的决策与经验供后续会话检索
- 在 CI 流水线中无人值守执行任务

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Orchestration for Claude Code on shared repos, with Codex CLI and Antigravity CLI (`agy`) as task runners — single
> L13: It adds file locking, knowledge capture, task planning, drift detection, and multi-tool orchestration to your devel

## 星数曲线

```mermaid
xychart-beta
    title "nxtg-ai/forge-orchestrator 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 167 --> 169
    line [168, 168]
```

2026-11-25 168 → 2026-12-24 168（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `d2b36c3c75de` · [字段定义](../../DATASET.md)*
