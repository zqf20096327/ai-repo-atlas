# Johngoel2000/ragas

⭐ 660 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Johngoel2000/ragas) · [官网](https://johngoel2000.github.io/ragas/) · 组织维护

**面向 RAG/LLM 应用的评估框架：量化检索与生成质量**

Ragas 是一个开源的 LLM 应用评估框架，围绕 EvaluationDataset 对象组织测试数据（JSONL 格式的问题、标准答案与检索上下文），通过 ragas evaluate 命令运行评分，提供 faithfulness、answer relevancy、context precision、context recall 等指标，支持切换生成模型后对同一数据集重跑并对比分数差异，结果可导出为 CSV 附到发布流程。README 以 Windows 10/11 为参考平台，MIT 许可，并提示指标名与结果格式可能随版本变化，建议固定版本以保证可复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 EvaluationDataset/SingleTurnSample 加载 JSONL 测试数据
- 提供 faithfulness、context precision/recall 等 RAG 指标
- ragas evaluate 命令行执行评估，支持导出 CSV 分数表
- 支持更换生成模型后对同数据集重跑并对比分数

## 适用场景

- 每次发布前对 RAG 管线做回归评分
- 更换生成模型后对比同一测试集上的指标变化
- 排查 context_recall 失败时定位检索器或提示词问题

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L26: Most mornings start with `ragas evaluate` on the last night's regression run. The engineer pulls the per metric bre
> L60: Ragas is an open source evaluation framework maintained by its project team. Metric names and results formats may c

## 星数曲线

```mermaid
xychart-beta
    title "Johngoel2000/ragas 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 624
    line [43, 178, 256, 372, 434, 495, 560, 572, 572]
```

2026-12-24 43 → 2027-01-02 572（+529）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c21f34534e34` · [字段定义](../../DATASET.md)*
