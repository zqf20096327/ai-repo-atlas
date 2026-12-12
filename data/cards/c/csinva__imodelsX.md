# csinva/imodelsX

⭐ 177 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/csinva/imodelsX) · [官网](https://csinva.io/imodelsX/) · 组织维护

**面向文本数据的 sklearn 兼容可解释建模库**

提供一组 sklearn 风格的文本解释与建模工具：Tree-Prompt、iPrompt、AutoPrompt 等方法用 LLM 生成提示或解释数据模式，SASC 解释黑盒文本模块，Aug-Linear/Aug-Tree 用 LLM 提取特征后拟合线性模型或决策树（测试时推理快且透明），QAEmb 生成可解释嵌入，另含 LLM 调用封装、数据集加载与 ngram 基线等工具。面向需要解释文本模型/数据的研究者与开发者，通过 pip 安装，LLM 可选本地 huggingface 模型或多家 API。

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

- 多种基于 LLM 的自然语言解释算法（iPrompt、D3、SASC 等）
- Aug-Linear/Aug-Tree 测试时推理快且完全透明
- 统一 LLM 封装，支持本地 hf 模型与多家 API，带缓存
- 全部模型遵循 scikit-learn API，含数据集加载工具

## 适用场景

- 用自然语言解释数据集或黑盒模块的模式
- 训练既可解释又保持性能的文本分类/回归模型
- 统一接口调用多家 LLM 做批量实验

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3:  Scikit-learn friendly library to explain, predict, and steer text models/data. Also a bunch of utilities for gettin
> L63: Methods that need next-token probabilities or embeddings (e.g. Tree-Prompt, Aug-Linear, linear finetuning) require 
> L106: Use these just a like a scikit-learn model. During training, they fit better features via LLMs, but at test-time t

## 星数曲线

```mermaid
xychart-beta
    title "csinva/imodelsX 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 176 --> 178
    line [177, 177]
```

2026-11-13 177 → 2026-12-12 177（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `d550ce7aa211` · [字段定义](../../DATASET.md)*
