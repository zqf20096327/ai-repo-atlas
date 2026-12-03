# pentoai/ml-ralph

⭐ 43 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/pentoai/ml-ralph) · 组织维护

**面向 ML 工程师的终端自主实验 agent**

带终端 UI 的自主 ML 工程 agent，通过 PRD 接收目标后自动执行实验循环：验证数据、生成假设、运行实验、记录指标并跨迭代积累结构化结论。内置 4 阶段认知循环（UNDERSTAND→STRATEGIZE→EXECUTE→REFLECT）、评估前强制 git 提交、密封 holdout 与独立 verifier 的完成门控，以及墙钟/美元/GPU 小时的运行预算上限。基于 Bun 与 tmux 运行，依赖已认证的 Claude Code CLI。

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

- 4 阶段认知循环与 300 词上限的可修订结论文件
- 评估绑定 git commit、密封 holdout 与独立 verifier 门控
- 支持双 worker 并行迭代与 git worktree 隔离
- 墙钟/美元/GPU 小时多维度运行预算控制

## 适用场景

- 让 agent 自主迭代 ML 实验并追踪指标
- 在固定预算内运行实验搜索与调参
- 防止过拟合：通过 holdout 与 verifier 门控确认结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: An autonomous ML engineering agent with a terminal user interface. ml-ralph automates the experiment loop — planning
> L22: - Claude Code CLI, installed and authenticated

## 星数曲线

```mermaid
xychart-beta
    title "pentoai/ml-ralph 星数(近 5 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-26", "2026-11-28", "2026-12-03"]
    y-axis "stars" 39 --> 44
    line [40, 41, 42, 43, 43]
```

2026-10-31 40 → 2026-12-03 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `5759d43cd782` · [字段定义](../../DATASET.md)*
