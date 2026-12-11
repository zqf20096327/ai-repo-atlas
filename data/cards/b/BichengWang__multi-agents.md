# BichengWang/multi-agents

⭐ 198 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/BichengWang/multi-agents) · [官网](https://bichengwang.github.io/multi-agents/) · 个人维护

**在隔离 worktree 中运行编码 agent 团队并与单 agent 对比成本效果**

以 PyPI 包形式提供的多 agent 编排 CLI：在 git worktree 隔离环境中以 solo、review（编码⇄评审循环）、best（并行+裁判）、plan（规划-并行-合并）四种拓扑运行编码 agent 团队，worker 为 Claude Code、Codex CLI 或经 OpenAI Agents SDK 接任意模型的内置 agent。每次运行返回补丁与逐 agent 的 token/成本/时长记录，工作树默认不动，支持 --issue/--pr/--check 与 --max-cost 预算。附带基准测试，在模型训练截止后的任务上做团队与单 agent 的配对成本对比。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- solo/review/best/plan 四种团队拓扑，worker 可混用不同 CLI 与模型
- 每个 agent 独立 git worktree，逐 agent 记录 tokens、成本与秒数
- --max-cost 预算控制与沙箱权限模式（safe/bypass）
- 基准测试输出解决率 95% 置信区间、McNemar 配对检验与单任务成本

## 适用场景

- 在我的仓库里让多个编码 agent 分工完成测试修复任务
- 测量团队编排相比单 agent 是否值得额外的 token 成本
- 从 GitHub issue 自动生成草稿 PR 并跑测试校验
- 作为 Claude Code/Codex 的插件从正在运行的 agent 中调起团队

## 场景标签

`多智能体` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L18: multi-agents architecture: entry points feed a team runner (solo, review, best, plan topologies; Claude Code, Codex
> L20: > **North star:** most agent orchestrators skip one question, and the benchmark here answers it:
> L26: gets its own git worktree. You get one patch back, plus an itemized record of every agent call:

## 星数曲线

```mermaid
xychart-beta
    title "BichengWang/multi-agents 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-28", "2026-12-06", "2026-12-11"]
    y-axis "stars" 154 --> 206
    line [158, 162, 193, 199, 200, 201, 202, 198, 198]
```

2026-11-12 158 → 2026-12-11 198（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `561513b63f17` · [字段定义](../../DATASET.md)*
