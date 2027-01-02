# csinva/imodelsX

⭐ 178 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/csinva/imodelsX) · [官网](https://csinva.io/imodelsX/) · 个人维护

**sklearn 兼容的文本可解释建模库，用 LLM 解释与预测文本数据**

scikit-learn 兼容的 Python 库，提供多种用 LLM 解释和预测文本数据的算法：Tree-Prompt、iPrompt、AutoPrompt 生成提示以解释或引导 LLM，D3/SASC 解释数据分布差异或黑盒模块，Aug-Linear/Aug-Tree/QAEmb 用 LLM 提取特征后拟合可解释模型（测试时无需 LLM）。附带统一 LLM wrapper（支持本地 HuggingFace 模型与 OpenAI/Anthropic/Azure 等多家 API，自动缓存）、数据集加载与 n-gram 基线工具。需要 API key 或本地模型；需要下一 token 概率/嵌入的方法仅限本地 hf 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 种可解释建模/引导算法，均走 sklearn fit/predict 接口
- 统一 LLM wrapper：hf/openai/azure/anthropic/claude-code/codex 前缀选择提供商，输出缓存于 ~/.CACHE_LLM
- Aug-Linear fast_inference：编译为 n-gram 字典后可在纯 CPU 上对原始文本打分
- 可选 LoRA 微调（pip install 'imodelsx[lora]'）

## 适用场景

- 为文本分类/回归得到自然语言解释或可解释的线性/树模型
- 自动发现两个文本数据集之间的分布差异描述
- 用 LLM 解释自己模型的黑盒行为（SASC）
- 快速调用多家 LLM API 并缓存结果做批量实验

## 场景标签

 · 领域:机器学习/可解释性工具

## 证据(README 行号)

> L3:  Scikit-learn friendly library to explain, predict, and steer text models/data. Also a bunch of utilities for gettin
> L63: Methods that need next-token probabilities or embeddings (e.g. Tree-Prompt, Aug-Linear, linear finetuning) require 

## 星数曲线

```mermaid
xychart-beta
    title "csinva/imodelsX 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 176 --> 179
    line [177, 178, 178]
```

2026-12-04 177 → 2027-01-02 178（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `57ded3a6181b` · [字段定义](../../DATASET.md)*
