# run-llama/ParseBench

⭐ 670 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/run-llama/ParseBench) · [官网](https://arxiv.org/abs/2604.08538) · 组织维护

**为开发者提供文档解析工具的基准评测：检验 PDF 解析输出对 AI agent 是否可靠**

一个评测文档解析工具将 PDF 转为结构化输出质量的基准：ParseBench v1 覆盖约 2,000 页经人工核验的企业文档（保险、金融、政府），分表格、图表、内容忠实性、语义格式、视觉定位五个维度；ParseBench 2 扩展为六个维度共 4,317 个页面级测试用例，并采用严重度感知的评分机制。提供 CLI（parse-bench）一键下载数据集、运行 180+ 个解析 pipeline 并输出分数，附带在线排行榜，也可对自己编写的解析器评分。运行需配置待评测工具的 API key。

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

- 六维度评分：文本、格式、表格、图表、布局定位、表单
- 严重度感知评分：严重错误无法靠恢复多数内容掩盖
- 180+ 可运行 pipeline，支持自定义解析器接入评分
- CLI 一键下载数据集并运行评测

## 适用场景

- 为 PDF 解析方案选型前跑基准对比分数
- 评测自研解析器在表格、图表、表单上的表现
- 复现论文基线或向排行榜提交开源权重模型结果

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
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 644 --> 672
    line [646, 648, 650, 652, 658, 659, 660, 661, 664, 665, 666, 668, 667, 668, 670, 670]
```

2026-11-19 646 → 2026-12-18 670（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `fa93109f70b5` · [字段定义](../../DATASET.md)*
