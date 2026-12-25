# WecoAI/performance-without-slop

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/WecoAI/performance-without-slop) · [官网](https://lab.weco.ai/published/performance-without-slop-how-good-are-agents-at-sh-eb9e877b26c6af91) · 组织维护

**衡量编码 agent 能产出可合并性能优化的基准**

由 Weco AI 维护的基准，任务取自其系统向 274 个开源项目提交并被维护者合并的 522 个性能优化 PR 中的子集。agent 在 PR 合并前的项目上优化同一指标（运行时间/内存/吞吐），补丁的 Mergeable Score 结合性能增益与由维护者历史行为训练的接受概率预测器。默认 20 个任务，另提供 145 个任务的完整集；带评分 CLI，可直接对已有 PR 或 diff 打分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Mergeable Score：性能增益 × 维护者接受概率
- 接受概率预测器基于 286 个已合并 PR 的真实数据训练
- 内置两个 LLM 评审对补丁打分
- 支持对已有 GitHub PR 或 diff 文件直接评分

## 适用场景

- 评测自己的编码 agent 在真实开源项目上的性能优化能力
- 复现或对比报告中各模型的成绩
- 对自己已有的性能补丁估算可合并性得分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **How good are agents at shipping mergeable performance optimizations?**
> L20: |`pws`|20|**PWS**, the benchmark and the default set: 20 tasks from 20 projects|

## 星数曲线

```mermaid
xychart-beta
    title "WecoAI/performance-without-slop 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `631222cdcff7` · [字段定义](../../DATASET.md)*
