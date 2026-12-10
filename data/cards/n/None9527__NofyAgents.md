# None9527/NofyAgents

⭐ 39 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/None9527/NofyAgents) · 个人维护 · 中文 README

**声明式 Agent 编排框架：让 coding agent 通过 CLI/MCP 构建并运行其他 agent**

基于 Rust 内核的声明式框架，将模型、提示、工具、上下文、策略、预算与会话组合为 agent 源项目；通过 104 个操作的开发协议（含 102 个入站 MCP 工具）完成创建、构建、验证、发布、激活与回滚。支持 Rhai、外部脚本、HTTP 与外部 MCP 工具接入，会话状态持久化且可暂停恢复。定位为可用开发者预览：无前端，完整 pi/Codex/OpenCode 行为预设未发布，完整自主改进闭环尚未端到端验收。面向希望以声明式方式构建 agent 系统的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 声明式源项目：模型、工具、策略、预算、会话均可组合与导出（含普通依赖清单）
- CLI、HTTP 与 MCP 编辑同一源；inbound MCP server 暴露 run/development/operations/full 工具集
- 递归自我改进以受控声明式循环实现，内核授权、审批、预算与取消作为强制边界
- 会话状态持久化，支持事件游标续读、审批决策与发布回滚

## 适用场景

- 让 coding agent 通过 MCP 创建、组合并验收新的 agent
- 以声明式源项目形式构建、发布并回滚 agent 部署
- 需要会话持久化、审批与预算控制的 agent 运行管理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A declarative framework for composing models, tools, workflows, memory, permissions, and sessions.**
> L13: - **Create and compose agents.** Configure models, prompts, tools, context, policies, budgets, and sessions. CLI an

## 星数曲线

```mermaid
xychart-beta
    title "None9527/NofyAgents 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-12-10"]
    y-axis "stars" 37 --> 40
    line [38, 39, 39]
```

2026-11-11 38 → 2026-12-10 39（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `74f01cab02f1` · [字段定义](../../DATASET.md)*
