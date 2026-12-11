# nf-core/drugresponseeval

⭐ 32 · Nextflow · MIT · 推送 2026-12-07 · [GitHub](https://github.com/nf-core/drugresponseeval) · [官网](https://nf-co.re/drugresponseeval) · 组织维护

**为研究者提供药物响应预测模型的标准化评估流程**

DrEval 由 drevalpy PyPI 包与 Nextflow 流水线两部分组成，用于以统计和生物学上可靠的方式评估药物响应预测模型：加载数据后按交叉验证训练与评估各模型，网格搜索确定最优超参数，可选随机化与稳健性测试，并生成结果汇总图。模型接口灵活，支持统计模型到神经网络，研究者可将自建模型加入目录。运行依赖 Nextflow，支持 conda/docker/singularity。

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

- 交叉验证评估与逐模型网格搜索调参的标准化流程
- 可选随机化测试与稳健性测试（N 次 重训练）
- 灵活模型接口，支持任意类型预测模型接入目录
- 基于 Nemenyi 检验的临界差异图排行榜

## 适用场景

- 将自己的药物响应预测模型与其他模型做公平对比
- 在多个公开药物响应数据集上做交叉验证基准测试
- 为论文生成可复现的模型评估结果与图表

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L24: **DrEval** is a bioinformatics framework that includes a PyPI package (drevalpy) and a Nextflow
> L28: standardized evaluation protocols and preprocessing workflows. With DrEval, hyperparameter
> L34: 2. All models are trained and evaluated in a cross-validation setting

## 星数曲线

```mermaid
xychart-beta
    title "nf-core/drugresponseeval 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-12-11"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-12 31 → 2026-12-11 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `827504b80370` · [字段定义](../../DATASET.md)*
