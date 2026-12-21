# csinva/imodelsX

⭐ 177 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/csinva/imodelsX) · [官网](https://csinva.io/imodelsX/) · 个人维护

**sklearn 兼容的文本可解释建模库：用 LLM 解释与预测文本数据**

面向文本数据的 scikit-learn 兼容 Python 库，提供两类能力：可解释建模/引导方法（Tree-Prompt、iPrompt、AutoPrompt、D3、SASC、Aug-Linear、Aug-Tree、QAEmb、KAN）生成自然语言解释或拟合可透明推理的模型，以及通用工具（LLM wrapper、数据集加载、ngram 线性模型、线性微调）。LLM 调用通过统一 checkpoint 前缀机制选择提供方，支持本地 huggingface 模型与多家 API，密钥按参数→环境变量→~/.文件顺序读取。方法以 demo notebook 展示用法。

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

- Tree-Prompt、iPrompt、SASC、D3 等多种自然语言解释与 prompt 引导方法
- Aug-Linear/Aug-Tree 训练时用 LLM 扩特征，测试时透明快速推理
- 统一 LLM wrapper 支持本地 huggingface 与多家 API 前缀选择
- sklearn 兼容 API，附 demo notebooks

## 适用场景

- 解释数据集中两类样本的分布差异
- 为黑盒文本模块生成自然语言解释
- 训练测试时无需 LLM 的透明文本分类器
- 统一接口调用本地与 API 大模型并缓存结果

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3:  Scikit-learn friendly library to explain, predict, and steer text models/data. Also a bunch of utilities for gettin
> L106: Use these just a like a scikit-learn model. During training, they fit better features via LLMs, but at test-time t

## 星数曲线

```mermaid
xychart-beta
    title "csinva/imodelsX 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 176 --> 178
    line [177, 177]
```

2026-11-22 177 → 2026-12-21 177（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8842b641aa9a` · [字段定义](../../DATASET.md)*
