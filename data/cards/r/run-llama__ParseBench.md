# run-llama/ParseBench

⭐ 666 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/run-llama/ParseBench) · [官网](https://arxiv.org/abs/2604.08538) · 组织维护

**评测文档解析工具 PDF 转结构化输出质量的基准**

面向 AI agent 场景的文档解析基准：以人工核验的企业文档页面（保险、金融、政府）为测试集，衡量解析工具输出是否保留 agent 决策所需的结构与语义，覆盖文本、格式、表格、图表、版面与表单六个维度，采用按严重度分级的评分机制。提供 parse-bench CLI 下载数据集、运行 180+ 条 pipeline 并输出各维度分数与总分区；内置 LlamaParse、各 VLM API、云文档服务等论文基线，数据托管在 HuggingFace。运行需在 .env 中配置被测解析工具的 API key。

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

- 4,317 个页面级测试用例、六个能力维度、severity-aware 评分
- 180+ 条可评测 pipeline，含 21 条论文基线
- 支持将自己的解析器输出按结果布局提交评分
- 数据集托管于 HuggingFace，运行时自动下载

## 适用场景

- 为 agent 工作流选型 PDF 解析工具前先跑分对比
- 把自研解析器的输出接入基准得出六维度分数
- 向公开排行榜提交开源权重模型的解析结果

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L15: **ParseBench** is a benchmark for evaluating how well document parsing tools convert PDFs into structured output th
> L109: A **pipeline** is a document parsing tool or configuration that you want to evaluate. There are 180+ pipelines ava
> L98: **Prerequisites:** Create a `.env` file with the API key for the parsing tool you want to evaluate (see Configurati

## 星数曲线

```mermaid
xychart-beta
    title "run-llama/ParseBench 星数(近 21 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 608 --> 671
    line [620, 613, 626, 629, 631, 635, 638, 640, 642, 643, 646, 648, 650, 652, 658, 659, 660, 661, 664, 665, 666]
```

2026-11-02 620 → 2026-12-05 666（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `76bbea7ab1dc` · [字段定义](../../DATASET.md)*
