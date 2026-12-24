# stas00/ml-engineering

⭐ 19,907 · Python · CC-BY-SA-4.0 · 推送 2026-12-24 · [GitHub](https://github.com/stas00/ml-engineering) · [官网](https://stasosphere.com/machine-learning/) · 个人维护

**面向 LLM/VLM 训练工程师的开源工程方法论手册**

作者基于训练 BLOOM-176B、IDEFICS-80B 等大规模模型的经验编写的开放式技术资料集，内容覆盖大语言与多模态模型的训练、微调与推理的方法论、脚本与可直接复制的命令，附加速器算力/内存/网络速度对比表、PyTorch 分布式调试指南、slurm 备忘与多个基准测试工具。提供 PDF/EPUB 电子书版本、面向 AI agent 的 SKILL.md 技能文件，以及配套课程与演讲。内容以 CC BY-SA 4.0 分发。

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

- 提供训练/微调/推理的步骤化指令与可复制脚本
- torch-dist-bench.py、mamf-finder.py 等网络与算力基准工具
- PDF/EPUB 电子书版本及面向 AI agent 的 SKILL.md 文件
- 加速器 TFLOPS、显存、节点间/节点内网络速度对比表

## 适用场景

- 排查大规模 PyTorch 分布式训练中的挂起或中断问题
- 搭建 LLM 训练集群前评估加速器与网络存储配置
- 为 AI agent 配置机器学习工程与 GPU 集群验收技能

## 场景标签

`教程课程` `MLOps` · 领域:学习与行业

## 证据(README 行号)

> L5: This is an open collection of methodologies, tools and step by step instructions to help with successful training an
> L7: This is a technical material suitable for LLM/VLM training engineers and operators. That is the content here contain
> L31: I maintain two SKILL.md files that you can use to teach your AI agent:

## 星数曲线

```mermaid
xychart-beta
    title "stas00/ml-engineering 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19726 --> 19923
    line [19742, 19750, 19748, 19751, 19750, 19752, 19764, 19770, 19773, 19775, 19792, 19825, 19830, 19844, 19852, 19858, 19862, 19871, 19881, 19887, 19890, 19886, 19889, 19902, 19907, 19907]
```

2026-11-25 19,742 → 2026-12-24 19,907（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `433c1368d135` · [字段定义](../../DATASET.md)*
