# dpaluy/rubric_llm

⭐ 30 · Ruby · MIT · 推送 2026-12-27 · [GitHub](https://github.com/dpaluy/rubric_llm) · [官网](https://majesticlabs.dev/open-source) · 个人维护

**Ruby 开发者的 LLM 输出评测框架（LLM-as-Judge）**

面向 Ruby 应用的 LLM 评测 gem：提供 6 种 LLM-as-Judge 指标（正确性、相关性、事实准确性、忠实度、上下文精度/召回）、纯数学检索指标、批量评测聚合统计，以及带显著性检验与 Holm-Bonferroni 校正的 A/B 模型比较。通过 RubyLLM 接入各 provider，默认 judge 为 OpenAI 模型；集成 Minitest/RSpec，无需 Rails 或数据库。依赖 Ruby 3.4+ 与 RubyLLM ~> 2.3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种 LLM-as-Judge 质量指标，0.0–1.0 打分
- 纯数学检索指标，无需 LLM 调用与 API key
- A/B 模型比较含配对 t 检验与 Holm-Bonferroni 多重比较校正
- Minitest/RSpec 断言集成与批量评测线程池并发

## 适用场景

- 为 RAG 应用评测回答忠实度与上下文检索质量
- 对两个模型在自有数据集上做统计显著性比较
- 把 LLM 输出质量断言写进 Minitest/RSpec 测试

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Lightweight LLM evaluation framework for Ruby, inspired by DeepEval, powered by RubyLLM.
> L9: Provider-agnostic evaluation with pluggable metrics, statistical A/B comparison, and test framework integration: no 
> L156: These metrics use a judge LLM to evaluate quality. Each returns a 0.0–1.0 score. Faithfulness counts supported ans

## 星数曲线

```mermaid
xychart-beta
    title "dpaluy/rubric_llm 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-12-04 30 → 2027-01-02 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `6050cdb76317` · [字段定义](../../DATASET.md)*
