# tumf/conflux

⭐ 29 · Rust · 推送 2026-12-03 · [GitHub](https://github.com/tumf/conflux) · [官网](https://dev.to/tumf/conflux-release-a-spec-driven-orchestrator-for-parallel-ai-development-2gbc) · 个人维护

**面向开发者的规格驱动 AI 编码 agent 并行编排器**

用 Rust 编写的编排工具：基于 OpenSpec 规格驱动开发，把变更分派给 AI 编码 agent，无需持续人工监督即可完成申请、验收判定、归档与合并的全流程。每个变更分配独立 git worktree 实现并行；实现与验收角色分离，agent 可更换。提供 TUI（cflx）与 headless（cflx run）两种运行方式，通过 Unix socket 暴露 /api/v2 REST 接口，另有 cflx client 供其他 agent 委托控制并支持 stdio MCP。安装途径见 QUICKSTART.md，cargo 在候选清单中标注为窗口外的安装说明行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 OpenSpec 的规格驱动开发流程（申请/验收/归档/合并）
- git worktree 独立工作树支持多变更并行
- 实现与验收角色分离，agent 可更换（Claude Code/Codex/OpenCode）
- TUI、headless、REST API 与 stdio MCP 多种控制方式

## 适用场景

- 夜间无人值守持续推进 AI 编码变更
- 多变更并行开发而不互相冲突
- 用不同 agent 分别承担编码与评审角色
- 通过 MCP/REST 把编排控制交给其他 agent

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L19: Conflux is a tool that orchestrates autonomous development by AI coding agents based on specification-driven develo
> L34: - **Parallel development with git worktree**: By assigning an independent worktree to each change, Conflux enables 
> L35: - **Vendor-independent agent choice**: Conflux is not locked to any specific vendor such as Claude Code, Codex, or 

## 星数曲线

```mermaid
xychart-beta
    title "tumf/conflux 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-27 29 → 2026-12-26 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `55dfba83e50d` · [字段定义](../../DATASET.md)*
