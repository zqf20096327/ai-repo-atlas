# zapier/AutomationBench

⭐ 492 · Python · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/zapier/AutomationBench) · [官网](https://zapier.com/benchmarks) · 组织维护

**面向开发者在真实商业工作流上评测 AI agent 的基准**

Zapier 发布的 AI agent 评测基准：任务覆盖销售、营销、运营、客服、财务、HR 六个领域，每个任务初始化由 47 个模拟 SaaS 工具构成的模拟商业环境（CRM、日历、收件箱等），以断言式规则对最终状态做程序化验证并输出 partial_credit 与通过率两项指标。仓库附带 CLI 评测器与 Web 结果可视化器；公开集为 30 个任务，官方榜单另用未公开的私有任务集计分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个商业领域共 30 个公开任务，外加 200 个 simple 基础任务
- 47 个模拟 SaaS 工具构成的模拟环境，断言式程序化评分
- CLI 支持 --model/--toolset/--reasoning-effort 等运行参数
- Web 可视化器支持多轮结果对比与成本估算

## 适用场景

- 评测模型在商业工作流任务上的工具使用能力
- 验证模型或 prompt 改动是否造成回归
- 在 Prime Intellect Environments Hub 上托管运行评测环境

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A benchmark for evaluating AI agents on realistic business workflows.
> L13: AutomationBench evaluates how well AI models complete realistic business workflows—the kind of tasks that happen da
> L26: The public set is 30 tasks, 5 per domain (AutomationBench 1.5). It replaces the 600-task public set of earlier vers

## 星数曲线

```mermaid
xychart-beta
    title "zapier/AutomationBench 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 421 --> 498
    line [427, 431, 433, 435, 442, 446, 447, 448, 450, 452, 456, 457, 461, 463, 464, 466, 470, 472, 473, 478, 481, 488, 491, 492, 492]
```

2026-12-04 427 → 2027-01-02 492（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a054f63dbe8b` · [字段定义](../../DATASET.md)*
