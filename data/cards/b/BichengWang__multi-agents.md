# BichengWang/multi-agents

⭐ 198 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/BichengWang/multi-agents) · [官网](https://bichengwang.github.io/multi-agents/) · 个人维护 · 中文 README

**在隔离 git worktree 中运行多智能体编码团队并量化成本与效果**

以 PyPI 包发布的 CLI 工具：在你的仓库上运行一组编码智能体，支持 solo、coder⇄reviewer、并行 best-of-N 与 planner 拆解四类团队拓扑；每个 worker 在独立 git worktree 中工作，复用已有的编码 CLI（Claude Code、Codex）或通过 OpenAI Agents SDK 调用任意模型。输出单个补丁与逐次调用的 token/成本/耗时记录，工作区默认不被改动。附带基准测试：用模型训练截止后新开的 GitHub issue 做配对比较，给出解决率置信区间、McNemar 检验与每任务成本。需要 Python 3.10+、uv、git 与至少一个已登录的编码 CLI。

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

- 四种团队拓扑：solo/review/best/plan，含 re-plan 与子任务审查
- 每个 worker 独立 git worktree，输出补丁与逐调用成本记录
- --max-cost 预算控制与 sandbox 权限模式（safe/bypass）
- 基准测试基于训练截止后的新 issue，官方隐藏测试评分

## 适用场景

- 在仓库里让多个编码智能体协作修复 bug 或通过测试
- 从 GitHub issue 自动生成补丁并开草稿 PR
- 测量多智能体团队相对单智能体的成本与解决率差异

## 场景标签

`多智能体` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L18: multi-agents architecture: entry points feed a team runner (solo, review, best, plan topologies; Claude Code, Codex
> L23: Run a team of coding agents on a task in your repository: a single agent, a coder ⇄ reviewer
> L155: The benchmark runs team specs against solo agents on GitHub issues opened after the models'

## 星数曲线

```mermaid
xychart-beta
    title "BichengWang/multi-agents 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-28", "2026-12-06", "2026-12-07"]
    y-axis "stars" 111 --> 210
    line [119, 158, 162, 193, 199, 200, 201, 202, 198, 198]
```

2026-11-07 119 → 2026-12-07 198（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `397aa34ed690` · [字段定义](../../DATASET.md)*
