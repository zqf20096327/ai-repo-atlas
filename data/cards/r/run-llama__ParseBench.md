# run-llama/ParseBench

⭐ 671 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/run-llama/ParseBench) · [官网](https://arxiv.org/abs/2604.08538) · 组织维护

**评测文档解析工具能否产出 AI agent 可用结构化输出的基准**

ParseBench 是一个面向 AI agent 场景的文档解析基准：以约 2,000 页人工核验的企业文档（保险、金融、政府）为基础，从表格、图表、内容忠实性、语义格式、视觉定位五个维度（ParseBench 2 扩展为六维、4,317 个测试用例）评分解析工具的输出。提供 parse-bench CLI，可从 PyPI 安装，一条命令下载 HuggingFace 数据集、运行 180+ 预置解析管线并输出各维度分数；也支持为自有解析器按指定目录布局提交结果评分。运行前需在 .env 配置被测解析工具的 API key。维护方为 run-llama（LlamaIndex 团队）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖文本、格式、表格、图表、布局、表单六个能力维度
- ParseBench 2 采用 severity-aware 评分，检测 140+ 类错误
- 内置 180+ 条解析管线，含 LlamaParse、OpenAI、Anthropic、Google 等接入
- 数据集托管于 HuggingFace，运行管线时自动下载

## 适用场景

- 为团队的文档解析方案在标准基准上跑分对比
- 用 severity-aware 指标检验解析器是否丢失关键语义（如删除线价格、表头错位）
- 提交自有解析器的输出，按统一评分规则获得可复现分数

## 场景标签

`模型评测` `文档解析` · 领域:评测与运维

## 证据(README 行号)

> L15: **ParseBench** is a benchmark for evaluating how well document parsing tools convert PDFs into structured output th
> L109: A **pipeline** is a document parsing tool or configuration that you want to evaluate. There are 180+ pipelines ava
> L98: **Prerequisites:** Create a `.env` file with the API key for the parsing tool you want to evaluate (see Configurati

## 星数曲线

```mermaid
xychart-beta
    title "run-llama/ParseBench 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-24"]
    y-axis "stars" 657 --> 672
    line [658, 659, 660, 661, 664, 665, 666, 668, 667, 668, 670, 671]
```

2026-11-25 658 → 2026-12-24 671（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `bad1fd9413cc` · [字段定义](../../DATASET.md)*
