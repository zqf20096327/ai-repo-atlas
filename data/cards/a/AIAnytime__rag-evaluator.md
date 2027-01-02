# AIAnytime/rag-evaluator

⭐ 46 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/AIAnytime/rag-evaluator) · 组织维护

**面向 RAG 开发者的传统指标文本评测 Python 库**

一个用于评测检索增强生成（RAG）系统的 Python 库，以生成文本与参考文本的对比为核心，提供 BLEU、ROUGE-1、BERT Score、Perplexity、Diversity、MAUVE、METEOR、CHRF、Flesch 阅读度等 11 项传统指标，并附各分数区间的解释说明。通过 pip 安装，另提供基于 Streamlit 的 Web 界面（需自行建虚拟环境并运行 app.py），并带 unittest 测试入口。README 以传统评测方式为范围定位，面向构建或评估 RAG 系统的开发者。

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

- 提供 11 项传统文本评测指标并附分数区间解读
- pip 安装的 Python 库，含 RAGEvaluator 接口
- 附 Streamlit Web 应用用于运行评测
- 提供 unittest 测试命令与 MIT 许可

## 适用场景

- 对 RAG 系统生成文本与传统指标基准做量化评估
- 用 Streamlit 界面交互式查看生成质量分数
- 为文本生成管线接入 BLEU/ROUGE/BERTScore 等指标

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: RAG Evaluator is a Python library for evaluating Retrieval-Augmented Generation (RAG) systems. It provides various m
> L41: The RAG Evaluator provides the following metrics:
> L43: 1. **BLEU** (0-100): Measures the overlap between the generated output and reference text based on n-grams.

## 星数曲线

```mermaid
xychart-beta
    title "AIAnytime/rag-evaluator 星数(近 3 点)"
    x-axis ["2026-12-03", "2027-01-01", "2027-01-02"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-12-03 45 → 2027-01-02 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6d40135aae7f` · [字段定义](../../DATASET.md)*
