# MHKhan50/ChronoFact-AgentBench

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MHKhan50/ChronoFact-AgentBench) · 个人维护

**对本地 LLM 时效性知识声明验证做可复现评测的基准工具**

面向 LLM 评测的可复现实验框架：在 TimeStress 数据集上比较纯文本提示基线与调用日期区间工具的 agent，覆盖 correct/incorrect/transitional 三类标签。提供五种策略（majority、interval_rule、三种 Ollama 条件）、弃答计入错误的指标、工具调用轨迹记录、McNemar 检验与混淆矩阵输出。LLM 对比为可选环节，确定性基准不需要 GPU，模型可写 Python 表达式由受限求值器执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种验证策略对比：纯文本记忆、仅日期区间、含重叠标志
- 输出工具调用轨迹、弃答统计与按粒度分层的准确率
- 固定数据版本与 SHA-256 校验、seed=17 的可复现流程
- 附带论文 PDF 与 Zenodo DOI

## 适用场景

- 评估本地小模型在时效性事实声明上的分类表现
- 比较纯文本提示与工具增强 agent 的差异
- 复现带显式工具轨迹的 agent 评测协议

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L8: ChronoFact-AgentBench is a reproducible evaluation harness for comparing a text-only language-model baseline with a 
> L16: The project does not claim a new dataset or a new temporal-reasoning algorithm. Its contribution is a reproducible 
> L141: ## Optional local Ollama evaluation

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/ChronoFact-AgentBench 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 11
    line [7, 9, 10, 10]
```

2026-12-26 7 → 2027-01-01 10（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `75054fddefa0` · [字段定义](../../DATASET.md)*
