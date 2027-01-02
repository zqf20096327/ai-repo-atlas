# daisybio/drevalpy

⭐ 50 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/daisybio/drevalpy) · [官网](https://www.nature.com/articles/s41467-026-72903-w) · 组织维护

**药物响应预测模型的标准化评估与基准测试工具包**

面向癌细胞系药物响应预测的 Python 评估套件：提供维护的基线模型目录、金标准数据集、统一评估协议与预处理流程、置换检验消融分析、跨研究泛化评估与超参数调优；通过 Nemenyi 检验绘制临界差异图并生成 HTML 报告。用户通过命令行或 Python API 运行实验，也可使用配套 Nextflow 流水线复现完整分析。论文发表于 Nature Communications，由 TUM 与 FU Berlin 合作维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 维护基线模型目录与金标准基准数据集
- 基于 Nemenyi 检验的临界差异图与 HTML 报告
- 支持 leave-cell-line-out 等交叉验证划分策略
- 配套 nf-core/drugresponseeval Nextflow 流水线

## 适用场景

- 为新提出的药物响应预测模型做标准化基准对比
- 在多个数据集上评估模型的跨研究泛化能力
- 用置换检验做消融分析并生成论文用图表

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L19: - DrEval is a toolkit that ensures drug response prediction evaluations are statistically sound, biologically meani
> L20: - Focus on model innovation while using our automated standardized evaluation protocols and preprocessing workflows
> L31: 3. Consistent application-driven evaluation

## 星数曲线

```mermaid
xychart-beta
    title "daisybio/drevalpy 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-31", "2027-01-02"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-12-03 48 → 2027-01-02 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1db66af944fc` · [字段定义](../../DATASET.md)*
