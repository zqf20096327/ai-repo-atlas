# run-llama/ParseBench

⭐ 666 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/run-llama/ParseBench) · [官网](https://arxiv.org/abs/2604.08538) · 组织维护

**评测文档解析工具能否产出 AI agent 可用结构化输出的基准**

ParseBench 是一个文档解析基准，评测各类解析工具将 PDF 转为结构化输出的能力，检验输出是否保留 agent 自主决策所需的结构与语义。v1 覆盖约 2,000 页经人工核验的企业文档（保险、金融、政府），按表格、图表、内容忠实性、语义格式、视觉定位五个维度计分；ParseBench 2 扩展至 4,317 个测试用例并新增表单维度，采用严重度感知评分。提供 pip 安装的 parse-bench CLI，一条命令下载数据集、运行 180+ 预置 pipeline 并输出分数，数据集托管在 HuggingFace。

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

- 四个能力维度加表单维度的页面级测试集（v2 共 4,317 用例）
- 严重度感知评分：内容恢复分与严重度上限取低值
- 180+ 预置评测 pipeline，含自有解析器评分接口
- 公开排行榜并核验已发布输出，评分器更新后自动重算

## 适用场景

- 在接入 agent 前评测候选 PDF 解析工具的输出质量
- 为自己的解析器在六个维度上跑分并与排行榜对比
- 定位解析器在表格表头、删除线、表单等难例上的错误

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L15: **ParseBench** is a benchmark for evaluating how well document parsing tools convert PDFs into structured output th
> L30: One command downloads the dataset to `./data_parsebench-2`, runs a pipeline on every subset and writes the six dime
> L109: A **pipeline** is a document parsing tool or configuration that you want to evaluate. There are 180+ pipelines ava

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bd247532431c` · [字段定义](../../DATASET.md)*
