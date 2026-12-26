# microsoft/FinanceBenchmark

⭐ 10 · Python · MIT · 推送 2026-06-15 · [GitHub](https://github.com/microsoft/FinanceBenchmark) · 组织维护

**面向金融 Agent 的基准评测：三类任务+LLM 评分**

微软发布的金融 Agent 评测基准，覆盖三类任务：财务义务查询（经 MCP 连接 Dynamics 365 Finance 后端）、上市公司财务表现研究、商业简报生成，约 300 道题。管线分推理、评估、分析三阶段脚本，用基于 rubric 的 LLM judge 打分，并在 Finance Agent、Anthropic Claude CLI、OpenAI Responses API 之间比较。ERP QA 路径需预配 Dynamics 365 沙箱并导入合成数据，其余仅需网络搜索。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 300 道题覆盖 ERP QA、财务实体研究、商业简报三类任务
- 经 MCP 工具接入 Microsoft Dynamics for Finance 活数据源
- LLM judge 基于 rubric assertions 打分并做 provider 间比较
- 数据集 data/dataset.yaml 预置，配置集中于 config.yaml

## 适用场景

- 评测自己的金融 Agent 在三类财务任务上的表现
- 对比不同模型/Agent 在相同金融题集上的得分
- 搭建带合成 ERP 数据的 MCP 评测后端

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L3: A benchmark for evaluating financial agents on three types of tasks: (1) financial obligations research, (2) financi
> L22: |Stage|Script|Output|
> L25: |Evaluation|`scripts/evaluation/evaluate.py`|`results/eval_results_{model}_{inf_slug}_{eval_slug}.json`|

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FinanceBenchmark 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-21 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cbdae415d0d8` · [字段定义](../../DATASET.md)*
