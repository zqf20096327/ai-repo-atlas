# pentoai/ml-ralph

⭐ 43 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/pentoai/ml-ralph) · 组织维护

**给 ML 研究者的自主实验循环工具：自主验证 agent 产出**

一个自主 ML 实验循环工具：在后台运行规划、执行、分析、学习提取的循环，并对每轮结果自行打分、审查和门槛判定，只有通过 runner 验证（提交锁定、复现校验、密封 holdout、独立 verifier）才晋升候选。可通过 CLI、MCP server 或 TUI 操作，研究本身由其 spawn 的 Claude Code 会话执行。支持双 worker 并行、Optuna 数值扫参（tune）、结果复现校验（reproduce）、git tag ralph/best 标记晋升。要求 Bun v1.0+、git、Python 及已认证的 Claude Code CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台自主实验循环，runner 独立打分与晋升判定
- MCP server（TypeScript SDK v2）暴露 15 个 typed 工具、8 类 resources
- ml-ralph reproduce 在一次性 worktree 中复现 eval 并输出 verdict
- 双 worker 并行迭代，共享预算与 log，按 seed-noise margin 逐个裁决

## 适用场景

- 让 agent 在我的 ML 项目里自主跑实验并由 runner 验证结果
- 通过 MCP 让 Claude Code 等客户端代为设置并监控实验
- 校验某次 eval 的指标是否可在锁定提交上复现

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: An autonomous ML research loop that does not take the agent's word for its results. ml-ralph runs the experiment loo
> L8: You operate it from the **CLI**, from any **MCP client** (Claude Code, pi, an IDE) or in a small **TUI**. All three 
> L54: - Claude Code CLI, installed and authenticated (it is the research agent)

## 星数曲线

```mermaid
xychart-beta
    title "pentoai/ml-ralph 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-28", "2026-12-19"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-11-20 41 → 2026-12-19 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1dba2e39ea79` · [字段定义](../../DATASET.md)*
