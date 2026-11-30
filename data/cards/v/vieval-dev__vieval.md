# vieval-dev/vieval

⭐ 73 · TypeScript · MIT · 推送 2026-11-14 · [GitHub](https://github.com/vieval-dev/vieval) · [官网](https://vieval.dev/en/) · 个人维护 · 中文 README

**面向 agent 与模型的 Vitest 风格评测框架**

基于 Vitest 的评测框架，让评测代码贴近产品代码组织：提供 describeTask/caseOf 等编写 API、项目-评测-任务三层的矩阵调度（模型/场景/评分/数据集变体）、可重复的任务发现、实时 CLI 输出、JSON 报告产物与 report 命令。运行层级为 comparison→workspace→project→task→case，支持跨多个实现的横向对比与排行榜输出，提供 attempt/retry 可靠性估算机制。面向需要为 agent、模型和任务流水线编写可重复评测的开发者。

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

- Vitest 风格评测编写 API（describeTask/caseOf/expect）
- comparison→workspace→project→task→case 的分层运行模型
- 支持模型/场景/评分/数据集的矩阵展开与调度
- 同时输出终端可读结果与机器可读 JSON/报告产物

## 适用场景

- 为 agent 实现编写可重复的评测任务并生成报告
- 在多个模型/场景/数据集变体间做矩阵化评测调度
- 多 workspace 横向对比并按主分数生成排行榜

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: Vitest-style evaluation framework for agents, models, and task pipelines.
> L11: `vieval` keeps eval authoring close to product code while giving you repeatable task discovery, matrix scheduling, 

## 星数曲线

```mermaid
xychart-beta
    title "vieval-dev/vieval 星数(近 7 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-15", "2026-11-30"]
    y-axis "stars" 63 --> 74
    line [65, 71, 64, 71, 72, 73, 73]
```

2026-10-28 65 → 2026-11-30 73（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dab0fd3e2cf7` · [字段定义](../../DATASET.md)*
