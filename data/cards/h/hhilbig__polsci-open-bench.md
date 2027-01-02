# hhilbig/polsci-open-bench

⭐ 17 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/hhilbig/polsci-open-bench) · [官网](https://www.hannohilbig.com/llm-benchmark/) · 个人维护

**政治学文本分类任务上 25 个 LLM 的基准数据集**

政治学 LLM 基准的代码、任务与结果集合：对 25 个模型（13 个开放权重、12 个 API 模型）在 46 个政治学编码任务上各 100 条文本进行评分，以人工标注（来自任务原作者）为基准，用 mean F1 比较模型表现，并附成本数据。仓库提供任务文件、输出数据、复现脚本（venv + requirements.txt）、自定义任务/模型文档与引用文件；真实运行会调用已设 key 的 API 模型并产生计费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 46 个政治学编码任务、100 文本/任务，评分对照原作者人工标注
- 覆盖 25 个模型（13 开放权重 + 12 API），以 mean F1 比较
- 提供历史发布数据、任务溯源文档与复现/扩展文档
- 代码 MIT 许可，任务数据沿用各来源许可

## 适用场景

- 查找政治学文本分类任务上各模型的 F1 结果数据
- 复现或扩展基准：添加自定义任务或模型
- 引用该基准做学术研究

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L3: Code, tasks and results for the
> L6: This is a benchmark of 25 models, among them 13 open-weight and 12 API, on a

## 星数曲线

```mermaid
xychart-beta
    title "hhilbig/polsci-open-bench 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-30 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9be42bb2d954` · [字段定义](../../DATASET.md)*
