# csinva/iprompt

⭐ 48 · Jupyter Notebook · 推送 2026-12-05 · [GitHub](https://github.com/csinva/iprompt) · [官网](https://arxiv.org/abs/2210.01848) · 组织维护

**为研究人员生成数据集自然语言解释的自动提示库**

论文《Explaining Patterns in Data with Language Models via Interpretable Autoprompting》的官方代码，实现 iPrompt 算法：给定预训练 LLM 与数据样本，交替让 LLM 生成解释性自然语言提示，并按提示实际使用效果重排序，最终输出可解释的数据模式描述。以 imodelsx 包形式发布，提供 sklearn 风格 API 与 demo notebook；experiments 目录含论文实验的超参数与扫描脚本，notebooks 目录含输出分析与绘图脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- iPrompt 算法：LLM 生成解释与按提示性能重排序交替迭代
- 通过 imodelsx 提供 sklearn 风格 API
- experiments/scripts 目录含论文实验超参数
- notebooks 目录含结果分析与绘图脚本

## 适用场景

- 为数据集自动寻找自然语言的模式解释
- 在情感分类等任务上自动生成提示词
- 复现论文中的自动提示实验

## 场景标签

`提示工程` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L9:  Official code for using / reproducing iPrompt from the paper "Explaining Patterns in Data with Language Models via 
> L27:  Abstract : Large language models (LLMs) have displayed an impressive ability to harness natural language to perfor

## 星数曲线

```mermaid
xychart-beta
    title "csinva/iprompt 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 47 --> 49
    line [48, 48]
```

2026-12-06 48 → 2026-12-10 48（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6addf4ab5435` · [字段定义](../../DATASET.md)*
