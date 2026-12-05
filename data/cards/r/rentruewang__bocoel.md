# rentruewang/bocoel

⭐ 288 · Python · BSD-3-Clause · 推送 2026-11-30 · [GitHub](https://github.com/rentruewang/bocoel) · [官网](https://bocoel.rentruewang.com/) · 个人维护

**用贝叶斯优化采样子集来加速 LLM 评测的 Python 库**

面向需要评测大语言模型的研究者与开发者：先以嵌入模型编码语料库，再用贝叶斯优化（高斯过程+采集函数）挑选小的有代表性查询子集，用几十个样本对模型进行评测，从而降低评测成本。通过集成 huggingface transformers 与 datasets 支持 GPT2、Pythia、LLAMA 等模型；模块化设计，评测结果由提供的 manager 工具管理。pip 安装，可选依赖可整体安装。仓库已于 2025/09/14 归档，作者转入其他项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 贝叶斯优化选择最优评测子集，几十个样本即可评测
- 嵌入编码 + N-sphere 表示/隐空间白化增强评测质量
- 通过 huggingface transformers 集成支持 GPT2/Pythia/LLAMA 等
- 模块化设计，带评测管理工具

## 适用场景

- 在预算有限时对 LLM 做基准评测
- 大规模语料库上筛选有代表性的评测样本
- 反向用语料库评估模型表现

## 场景标签

 · 领域:LLM 评测/机器学习工具

## 证据(README 行号)

> L17: ## Bayesian Optimization as a Coverage Tool for Evaluating Large Language Models
> L52: - 💂‍♂️ Uses the power of Bayesian optimization to select an optimal subset of samples for the language model to eva
> L54: - 🤗 Support for `GPT2`, `Pythia`, `LLAMA` and more through integration with huggingface transformers and datasets

## 星数曲线

```mermaid
xychart-beta
    title "rentruewang/bocoel 星数(近 2 点)"
    x-axis ["2026-11-02", "2026-12-05"]
    y-axis "stars" 287 --> 289
    line [288, 288]
```

2026-11-02 288 → 2026-12-05 288（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dd6bba92da55` · [字段定义](../../DATASET.md)*
