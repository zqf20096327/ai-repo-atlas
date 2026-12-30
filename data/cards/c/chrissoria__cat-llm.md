# chrissoria/cat-llm

⭐ 14 · HTML · GPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/chrissoria/cat-llm) · [官网](https://catllm.com) · 个人维护

**用 LLM 对开放式调查文本做分类的 Python/R/Stata 工具包**

面向需要处理开放式文本数据的研究者与开发者：用户给出分类类别（或让模型自动提取），工具批量调用 LLM 将每条文本编码为每类别 0/1 的数据框，输出可直接导出 CSV 做统计分析。提供分类、类别提取、类别稳定性探索、摘要与提示词优化五个核心函数；按调查、社交媒体、学术论文、政治文本、认知评估、网页内容拆分为多个领域包，统一由 cat-stack 引擎支撑。经与人工编码者一致性比较验证，含数百个单元测试。数据不能外传时可经 Ollama 用本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五大核心函数：classify/extract/explore/summarize/prompt_tune，各领域包共享同一接口
- 输出每类别 0/1 列的 DataFrame，直接导出 CSV 供统计分析
- 支持 GPT、Claude、Gemini 等托管模型及 Ollama 本地模型，经 REST API 直连
- 批量处理整个文本列，定位为规模化数据集构建而非单条查询

## 适用场景

- 把成百上千条开放式问卷回答批量编码为定量分析用的分类数据
- 用内置政治数据源做政策领域编码与意识形态分类
- 数据不出本机时用 Ollama 本地模型完成文本分类
- 从无预设方案的数据中自动提取类别并检验类别饱和度

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: CatLLM is a family of Python and R packages, with a Stata interface, that use large language models (LLMs) to classi
> L20: - **Category Assignment**: Classify responses into your predefined categories (multi-label supported)
> L124: No provider-specific SDKs are required at runtime. CatLLM communicates with all LLM providers (OpenAI, Anthropic, 

## 星数曲线

```mermaid
xychart-beta
    title "chrissoria/cat-llm 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-18", "2026-12-22", "2026-12-30"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-01 11 → 2026-12-30 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `49bafce6534d` · [字段定义](../../DATASET.md)*
