# fnnx-ai/scikit-llm

⭐ 3,542 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/fnnx-ai/scikit-llm) · [官网](https://beastbyte.ai/) · 组织维护

**将 LLM 封装为 scikit-learn 估计器的文本处理库**

Scikit-LLM 是一个 Python 库，把大语言模型封装为符合 scikit-learn 接口的估计器，用户可沿用 fit、predict、transform 工作流完成文本分类、抽取、打标、摘要、翻译、打分与嵌入。基础包支持 OpenAI、Ollama 及 OpenAI 兼容服务器，其他提供方通过额外 extras 安装（anthropic、google、litellm、typesafe），需 Python 3.10 以上。版本 2 为完全重写，与版本 1 代码不兼容，需参考迁移指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 作为 scikit-learn 估计器，兼容 fit/predict/transform 工作流
- 支持分类、抽取、打标、摘要、翻译、打分、嵌入七类文本任务
- 通过 LiteLLM 扩展接入所有其支持的提供方
- ZeroShotClassifier 等开箱即用的估计器与示例数据集

## 适用场景

- 在 scikit-learn 流水线中用 LLM 做零样本文本分类
- 对文本批量执行摘要、翻译或打标任务
- 为已有 ML 代码库添加 LLM 文本处理能力

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: Scikit-LLM lets you use large language models as scikit-learn estimators. You can
> L21: The base package works with OpenAI, Ollama and other OpenAI-compatible servers.

## 星数曲线

```mermaid
xychart-beta
    title "fnnx-ai/scikit-llm 星数(近 8 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-15"]
    y-axis "stars" 3540 --> 3544
    line [3541, 3542, 3543, 3542, 3543, 3541, 3542, 3542]
```

2026-11-16 3,541 → 2026-12-15 3,542（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a8725e710751` · [字段定义](../../DATASET.md)*
