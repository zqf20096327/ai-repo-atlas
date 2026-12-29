# mlbio-epfl/HeurekaBench

⭐ 25 · Python · MIT · 推送 2026-10-30 · [GitHub](https://github.com/mlbio-epfl/HeurekaBench) · [官网](https://brbiclab.epfl.ch/projects/heurekabench/) · 组织维护

**为 AI co-scientist 构建基准并做评测的框架**

HeurekaBench 用于在真实实验数据集上构建探索性、开放式科研问题的基准，并评测 AI co-scientist。每道题基于一篇科学研究及其代码仓库，由半自动流水线借助多个 LLM 抽取洞察并对照论文结论核验生成。框架分三阶段：洞察生成、问题生成（问答对）、问题求解（agent 自主执行多步分析并与已发表结论比对）。附带 sc-HeurekaBench 单细胞领域实例，含数据集下载、基线 agent 运行脚本与 GPT 判分的指标计算流程。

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

- 半自动基准构建流水线：LLM 抽取洞察并对照已发表结论核验
- 提供 sc-HeurekaBench 单细胞领域基准实例（MCQ 与开放题两版）
- 支持开源与闭源 LLM 基线运行，及 CellVoyager、Biomni 等示例 agent
- 含答案抽取与 LLM judge 指标计算的完整评测脚本

## 适用场景

- 在单细胞数据集上评测自己的 AI co-scientist agent
- 按指南为自己的科研领域构建新基准
- 以开源或闭源 LLM 作为基线复现评测结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: **HeurekaBench** is a framework to create benchmarks with exploratory, open-ended research questions on experimenta
> L25: In the question solving stage, an AI agent is provided with the questions from the benchmark and has to autonomousl

## 星数曲线

```mermaid
xychart-beta
    title "mlbio-epfl/HeurekaBench 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-06", "2026-12-25", "2026-12-26", "2026-12-29"]
    y-axis "stars" 21 --> 26
    line [22, 23, 24, 25, 25]
```

2026-11-30 22 → 2026-12-29 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `be253902443e` · [字段定义](../../DATASET.md)*
