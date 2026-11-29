# orhun/voff

⭐ 100 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/orhun/voff) · 个人维护

**为编程 agent 搭建团队工作流的 Rust 终端工具**

基于 Ratatui 的终端工作流构建器：根据项目自动创建一组 coding agent（Lead 与多个子 agent），将任务分配给多个 agent 并行实现，通过审批与评审机制整合结果，本地保存任务历史与状态。支持在同一团队中混用 Codex、Claude、Ollama、llama.cpp 提供的模型，跟踪 token 用量与每个 agent 的成本估算。通过 Cargo 安装，Arch Linux 亦有 pacman 包，面向使用 coding agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动按项目创建 agent 团队并并行执行任务
- 混用 Codex、Claude、Ollama、llama.cpp 的模型于同一团队
- 内置评审流程：Lead 校验结果并请求修复
- 跟踪 token 用量与每 agent 成本估算

## 适用场景

- 把一个开发任务拆分给多个 agent 并行实现
- 在终端里可视化查看 agent 工作流进展
- 控制多 agent 协作的 token 与成本开销

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Workflow builder for coding agents 🐶
> L40: - Mix providers and models from **Codex**, **Claude**, **Ollama**, and **llama.cpp** in one team.
> L41: - Delegate through nested teams and run independent tasks in parallel.

## 星数曲线

```mermaid
xychart-beta
    title "orhun/voff 星数(近 16 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 1 --> 109
    line [10, 47, 80, 84, 87, 10, 89, 91, 90, 92, 94, 97, 98, 99, 100, 100]
```

2026-10-27 10 → 2026-11-29 100（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `f18b4bb699f5` · [字段定义](../../DATASET.md)*
