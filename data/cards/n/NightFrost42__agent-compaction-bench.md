# NightFrost42/agent-compaction-bench

⭐ 6 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/NightFrost42/agent-compaction-bench) · 个人维护 · 中文 README

**评测 AI agent 上下文压缩插件与算法的基准测试框架**

以 Node.js CLI 提供的基准测试工具，将上下文压缩插件与独立算法在隔离子进程中按统一触发/保留预算运行，输出 Metrics v2 指标、2D ε-Pareto 排行榜、KV 缓存恢复曲线与离线交互式 HTML 报告，覆盖 P0 与 B01–B14 等任务集；内置配对基线、成本账本、重试调度与评分审计脚本，README 声明模型与插件中立，并披露代码部分由 AI 辅助开发。面向需要横向比较压缩方案的开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子进程隔离（per-arm worker isolation）与统一预算对齐消除跨插件污染
- 输出 2D ε-Pareto 排行榜、KV 缓存恢复曲线与离线交互报告（report.html/summary.json）
- 配对基线分母、成本账本与 2000 次分层配对 bootstrap 置信区间
- 支持 trace 重放（replay-trace）与无需插件/模型调用的本地诊断

## 适用场景

- 在统一任务集上对比多个上下文压缩插件的质量与成本
- 评估压缩方案对 KV 缓存命中与端到端延迟的影响
- 离线审阅已有测试运行的报告与诊断数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Fair, model-agnostic, subprocess-isolated benchmarking for AI agent context compaction.**
> L19: - **Fairness & Impartiality Commitment**: `agent-compaction-bench` is a neutral, model-agnostic, and plugin-agnosti
> L59: For a read-only review of an existing run, use `node cli.mjs analyze --run-dir <run> --out-dir <outside-runs>`.

## 星数曲线

```mermaid
xychart-beta
    title "NightFrost42/agent-compaction-bench 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-18", "2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-13 3 → 2027-01-01 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 low · 依据 README sha `5254033432b2` · [字段定义](../../DATASET.md)*
