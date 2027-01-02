# stas00/ml-engineering

⭐ 19,919 · Python · CC-BY-SA-4.0 · 推送 2026-12-31 · [GitHub](https://github.com/stas00/ml-engineering) · [官网](https://stasosphere.com/machine-learning/) · 个人维护

**LLM 训练/推理工程方法论与脚本的开源手册**

作者基于 BLOOM-176B、IDEFICS-80B 及 Contextual.AI 训练经验持续整理的技术笔记合集，面向 LLM/VLM 训练工程师与运维人员。内容以方法论、工具与可复制粘贴的命令为主，覆盖分布式调试、GPU 集群评估、网络/存储基准测试（torch-dist-bench、mamf-finder 等）、slurm 使用等。提供 PDF/EPUB 电子书版本托管于 Hugging Face hub，并附两个 SKILL.md 文件供 AI agent 使用。以 CC BY-SA 4.0 分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | CC-BY-SA-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 0,51 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:LINUX · 协议:—

## 能力要点

- 内置 torch-dist-bench.py、torch-distributed-gpu-test.py、mamf-finder.py 等基准/测试脚本
- 提供两个 SKILL.md 文件用于训练 AI agent 执行 ML 工程与 GPU 集群验收
- 含 PyTorch 调试指南、slurm 备忘单等即拷即用指南
- 提供 PDF/EPUB 电子书格式并定期重建

## 适用场景

- 大规模 LLM 训练遇到挂起/性能问题时查找调试方案
- 验收新 GPU 集群的计算、网络与存储能力
- 快速基准测试加速器实际 TFLOPS 与节点间吞吐
- 查阅 slurm 集群使用技巧

## 场景标签

`MLOps` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: This is an open collection of methodologies, tools and step by step instructions to help with successful training an
> L7: This is a technical material suitable for LLM/VLM training engineers and operators. That is the content here contain

## 星数曲线

```mermaid
xychart-beta
    title "stas00/ml-engineering 星数(近 23 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 19759 --> 19933
    line [19773, 19775, 19792, 19825, 19830, 19844, 19852, 19858, 19862, 19871, 19881, 19887, 19890, 19886, 19889, 19902, 19907, 19909, 19908, 19915, 19917, 19919, 19919]
```

2026-12-04 19,773 → 2027-01-02 19,919（+146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `33e8e91fb4b2` · [字段定义](../../DATASET.md)*
