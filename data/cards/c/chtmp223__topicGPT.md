# chtmp223/topicGPT

⭐ 435 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/chtmp223/topicGPT) · [官网](https://chtmp223.github.io/topicGPT) · 组织维护

**基于提示的 LLM 主题建模框架，供研究者做文本主题生成与分配**

该仓库是 NAACL'24 论文 TopicGPT 的配套代码与提示集合，以 `topicgpt_python` 包提供五个主函数：生成高层主题、生成低层主题、精炼主题（合并相似项、移除无关项）、为输入文本分配主题并附支撑引文、通过再提示校正分配结果。另提供指标计算函数（ARI、Harmonic Purity、NMI）评估与真值标签的对齐。支持 OpenAI、VertexAI、Azure、Gemini API 及 vLLM 后端；vLLM 推理需 GPU。使用 jsonl 输入格式，官方建议先在子集上用较便宜或开源模型试运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五函数流水线：生成/精炼/分配/校正主题
- 主题分配附带支撑引文
- 提供 ARI、Harmonic Purity、NMI 评估指标
- 支持 OpenAI、VertexAI、Azure、Gemini API 与 vLLM 后端

## 适用场景

- 对文档集合做层级主题发现
- 把文本分配到生成主题并给出依据引文
- 评估主题模型与真值标签的对齐度

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L4: This repository contains scripts and prompts for our paper "TopicGPT: Topic Modeling by Prompting Large Language Mod
> L14: - [11/09/24] Python package `topicgpt_python` is released! You can install it via `pip install topicgpt_python`. We

## 星数曲线

```mermaid
xychart-beta
    title "chtmp223/topicGPT 星数(近 10 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-27", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 425 --> 436
    line [427, 426, 427, 429, 430, 431, 432, 434, 435, 435]
```

2026-11-20 427 → 2026-12-19 435（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `591b4a2cf4cf` · [字段定义](../../DATASET.md)*
