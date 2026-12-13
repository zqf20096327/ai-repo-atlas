# run-llama/ParseBench

⭐ 667 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/run-llama/ParseBench) · [官网](https://arxiv.org/abs/2604.08538) · 组织维护

**评估文档解析工具对 AI Agent 可用性的基准**

ParseBench 是一个评测文档解析工具将 PDF 转为结构化输出的基准：v1 覆盖约 2,000 张人工核验的企业文档页面（保险、金融、政府），围绕五个能力维度组织；ParseBench 2 扩展为 4,317 个页面级测试用例、六个维度（新增表单），采用严重度感知评分。提供 CLI 命令下载数据集、运行 180+ 条解析 pipeline 并输出各维度分数，维护公开排行榜，也支持对自研解析器评分。需要配置待测解析工具的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ParseBench 2：4,317 个测试用例、六维度、严重度感知评分
- 180+ 条内置解析 pipeline，一条命令运行并打分
- 公开排行榜：文档解析器与视觉模型按统一指标对比
- 支持以 ParseBench 结果布局对自研解析器评分

## 适用场景

- 为 Agent 工作流选型文档解析工具
- 评估自研解析器在表格/图表/表单上的结构保真度
- 查看解析器与视觉模型的公开排行榜分数

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L15: **ParseBench** is a benchmark for evaluating how well document parsing tools convert PDFs into structured output th
> L17: The original benchmark (ParseBench v1) covers ~2,000 human-verified pages from real enterprise documents (insurance

## 星数曲线

```mermaid
xychart-beta
    title "run-llama/ParseBench 星数(近 18 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 635 --> 671
    line [638, 640, 642, 643, 646, 648, 650, 652, 658, 659, 660, 661, 664, 665, 666, 668, 667, 667]
```

2026-11-14 638 → 2026-12-13 667（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9bdeffa7167b` · [字段定义](../../DATASET.md)*
