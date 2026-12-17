# run-llama/ParseBench

⭐ 670 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/run-llama/ParseBench) · [官网](https://arxiv.org/abs/2604.08538) · 组织维护

**评测文档解析工具的基准：检验 PDF 解析结果能否供 AI agent 使用**

ParseBench 是一个文档解析评测基准，衡量各解析工具将 PDF 转为结构化输出时是否保留 agent 决策所需的结构与含义。v1 覆盖约 2,000 页经人工核验的企业文档（保险、金融、政府），按表格、图表、内容忠实性、语义格式、视觉定位五个维度组织；ParseBench 2 扩展至 4,317 个测试用例并新增表单维度，采用严重度感知计分。提供 pip/uv 安装的 parse-bench CLI，一条命令下载数据集、运行 180+ 条流水线并输出分数；维护公开排行榜，支持提交自研解析器评分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个能力维度（文本/格式/表格/图表/布局/表单）与严重度感知计分
- 180+ 条解析流水线可用一条命令运行并打分
- 数据集托管于 HuggingFace，运行流水线时自动下载
- 支持将自研解析器输出按结果布局提交评分

## 适用场景

- 选型前比较各家 PDF 解析工具在表格与图表抽取上的表现
- 为自己的文档解析器跑分并检查幻觉、漏读等失败模式
- 评估解析输出是否满足 agent 工作流的可审计要求

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L15: **ParseBench** is a benchmark for evaluating how well document parsing tools convert PDFs into structured output th
> L17: The original benchmark (ParseBench v1) covers ~2,000 human-verified pages from real enterprise documents (insurance
> L109: A **pipeline** is a document parsing tool or configuration that you want to evaluate. There are 180+ pipelines ava

## 星数曲线

```mermaid
xychart-beta
    title "run-llama/ParseBench 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 641 --> 672
    line [643, 646, 648, 650, 652, 658, 659, 660, 661, 664, 665, 666, 668, 667, 668, 670]
```

2026-11-18 643 → 2026-12-17 670（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `674fce73c4fc` · [字段定义](../../DATASET.md)*
