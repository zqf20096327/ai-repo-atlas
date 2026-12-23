# hpcaitech/ColossalAI

⭐ 41,421 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/hpcaitech/ColossalAI) · [官网](https://www.colossalai.org) · 组织维护 · 中文 README

**面向开发者的大模型分布式训练与推理加速框架**

Colossal-AI 提供一组并行化组件（数据并行、流水线并行、1D/2D/2.5D/3D 张量并行、序列并行、ZeRO、自动并行）与异构内存管理，让用户以接近单机写法的方式编写分布式深度学习训练与推理，并行策略可通过配置文件指定。README 给出 Llama 类模型在 H200/B200 上的训练基准，并收录 Colossal-LLaMA-2、ColossalChat（RLHF 流水线）、Open-Sora、Stable Diffusion 加速等应用案例，支持 NVIDIA CUDA GPU 与华为 Ascend NPU 两类硬件。安装途径包括 PyPI、源码与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.8 天,年发版 0,190 位贡献者
- 涨星:近 1 天 **+1**(自 20261016 起算)
- 安装:pypi 包 `colossalai` 月下载 12,511
- 平台:WINDOWS · 协议:—

## 能力要点

- 提供数据/流水线/张量/序列并行与 ZeRO、自动并行等并行策略
- 支持 NVIDIA CUDA GPU 与华为 Ascend 910B NPU
- 配置文件方式指定并行策略，数行代码启动分布式训练与推理
- 附带 Colossal-LLaMA-2、ColossalChat、Open-Sora 等应用方案

## 适用场景

- 在多卡/多机上训练或微调 7B–671B 级别的大模型
- 为 RLHF 训练流水线加速
- 在消费级 GPU 或 NPU 上降低大模型训练/推理的显存占用

## 场景标签

`微调` `模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L88: Colossal-AI provides a collection of parallel components for you. We aim to support you to write your
> L90: distributed training and inference in a few lines.
> L92: - Parallelism strategies

## 星数曲线

```mermaid
xychart-beta
    title "hpcaitech/ColossalAI 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 41417 --> 41433
    line [41423, 41427, 41424, 41426, 41427, 41426, 41427, 41432, 41430, 41429, 41428, 41429, 41426, 41427, 41429, 41427, 41424, 41422, 41418, 41419, 41420, 41421]
```

2026-11-24 41,423 → 2026-12-23 41,421（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `249857f8d586` · [字段定义](../../DATASET.md)*
