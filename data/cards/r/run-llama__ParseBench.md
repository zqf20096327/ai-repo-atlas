# run-llama/ParseBench

⭐ 670 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/run-llama/ParseBench) · [官网](https://arxiv.org/abs/2604.08538) · 组织维护

**评测文档解析工具能否产出 AI 代理可用的结构化 PDF 输出的基准**

ParseBench 是一个面向文档解析工具的评测基准：测试解析器将 PDF 转为结构化输出时，是否保留 AI 代理自主决策所需的结构与语义。v1 覆盖约 2,000 页人工核验的企业文档（保险/金融/政府），分表格、图表、内容忠实性、语义格式、视觉定位五个维度；ParseBench 2 扩展为六维度、4,317 个测试用例，并引入按严重程度计分的指标。提供 CLI（parse-bench）、180+ 预置 pipeline、HF 数据集与可提交结果的排行榜。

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

- 六个能力维度与严重度感知计分（内容恢复分与严重度封顶取低）
- 180+ 预置评测 pipeline，含 LlamaParse、OpenAI、Anthropic、Azure、AWS 等解析工具
- 支持将自有解析器输出写入指定目录后用 parse-bench 打分
- 数据集托管于 HuggingFace，运行时自动下载

## 适用场景

- 上线前对比多个文档解析器在表格/图表/格式上的表现
- 用自己的解析器输出跑官方计分器获取六维分数
- 为代理工作流选型时核查解析错误类型与严重度

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L15: **ParseBench** is a benchmark for evaluating how well document parsing tools convert PDFs into structured output th
> L10: > **New: ParseBench 2** — 4,317 test cases in six dimensions (now with forms), scored with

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `11660f16de15` · [字段定义](../../DATASET.md)*
