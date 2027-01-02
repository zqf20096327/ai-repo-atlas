# getupandwashits/agent-blinders

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/getupandwashits/agent-blinders) · 个人维护 · 中文 README

**给多智能体编码工作流提供上下文隔离与冷审计的工程化 harness**

面向多轮工程与递归自我改进任务的多智能体编排 CLI：以 T3 Code 原语为基础，通过 git worktree 提供 1–8 条隔离并行工作线，保持 main 分支干净；合并前路由到另一模型家族做排除作者聊天的冷审计，并输出绑定代码指纹的 3-gate JSON 凭据。跨代交接使用 ≤4 KiB JSON baton 丢弃冗余聊天，保留版本绑定的实验日志（lineage v2）与新鲜上下文撰写的单主题 ADR。依赖 T3 Code、Python ≥3.12、git 与 uv，经 uv tool install 安装。0.x 阶段次版本间不保证向后兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 1–8 条 git worktree 隔离并行线，hooks 保护 main 可发布
- 跨模型家族冷审计：排除作者聊天，凭据绑定代码指纹
- ≤4 KiB JSON baton 代际交接 + lineage v2 实验日志
- 支持跨仓库协作（coop 围栏租约）与 5 角色缓存命中率遥测

## 适用场景

- 让多个编码 agent 在同一仓库并行开发互不干扰
- 用另一模型家族审计代码变更以绕开本地最优
- 长期多代递归自我改进任务中防止上下文退化和遗忘

## 场景标签

`多智能体` `编码 Agent` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: On multi-round engineering and RSI tasks, a single agent hits context degradation, cross-turn amnesia, and concurre
> L24: **Requirements**: **T3 Code** (`delegate_task`, `runOnWorktreeCreate`, Antigravity / Codex / Claude Code routing, l
> L36:  The mainline agent drives the `blinders` **Agent-First CLI** (`blinders ... --json`, isolated venv) — factual `nex

## 星数曲线

```mermaid
xychart-beta
    title "getupandwashits/agent-blinders 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `246e90ab9eb6` · [字段定义](../../DATASET.md)*
