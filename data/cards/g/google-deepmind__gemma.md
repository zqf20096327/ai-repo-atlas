# google-deepmind/gemma

⭐ 5,910 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/google-deepmind/gemma) · [官网](https://gemma-llm.readthedocs.io) · 组织维护

**Google DeepMind 的 Gemma 开放权重 LLM 的 JAX 使用与微调库**

提供 `gemma` PyPI 包：基于 JAX 的库，用于运行、采样和微调 Google DeepMind 的 Gemma 系列开放权重 LLM（基于 Gemini 研究与技术）。支持多轮多模态对话的 ChatSampler API，兼容 Gemma 2/3/3n/4 各版本；文档含采样、多模态、微调、LoRA 等 Colab 教程，examples/ 目录附微调与采样脚本。需先安装 JAX（CPU/GPU/TPU），模型权重另行下载；GPU 建议 2B 检查点 8GB+ 显存、7B 检查点 24GB+ 显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ChatSampler API 支持多轮多模态对话，兼容 Gemma 2/3/3n/4
- 支持微调与 LoRA，附 Colab 教程与示例脚本
- 可在 CPU、GPU 和 TPU 上运行

## 适用场景

- 用 JAX 加载 Gemma 模型进行对话与采样
- 对 Gemma 检查点做微调或 LoRA 微调
- 在 GPU/TPU 上运行开放权重 LLM 做研究

## 场景标签

`微调` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L7: Gemma is a family of open-weights Large Language
> L13: JAX library to use and fine-tune Gemma.

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/gemma 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 5804 --> 5919
    line [5813, 5839, 5841, 5843, 5846, 5849, 5853, 5854, 5857, 5859, 5861, 5865, 5867, 5869, 5872, 5879, 5882, 5883, 5885, 5888, 5893, 5897, 5903, 5905, 5910]
```

2026-11-07 5,813 → 2026-12-07 5,910（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `bcd5c36be2a8` · [字段定义](../../DATASET.md)*
