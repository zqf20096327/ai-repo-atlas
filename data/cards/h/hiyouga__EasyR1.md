# hiyouga/EasyR1

⭐ 5,237 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hiyouga/EasyR1) · [官网](https://verl.readthedocs.io) · 个人维护

**面向研究者的多模态 RL 训练框架（veRL 分支）**

基于 veRL 的 RL 训练框架，支持 Llama3/Qwen2.5/Qwen3 系列语言模型与 Qwen2-VL/Qwen2.5-VL/Qwen3-VL 视觉语言模型的 GRPO、DAPO、Reinforce++ 等算法训练，支持 LoRA、checkpoint 恢复、Wandb/SwanLab/Mlflow/Tensorboard 跟踪。依赖 vLLM 的 SPMD 模式与 HybirdEngine 设计，提供 Docker/Apptainer 镜像与源码安装，支持 Ray 多节点训练 70B+ 模型，硬件需求表给出各模型规模显存估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 GRPO/DAPO/Reinforce++/ReMax/RLOO/GSPO/CISPO 七种 RL 算法
- 支持文本与视觉语言模型（Qwen2-VL/Qwen2.5-VL/Qwen3-VL）训练
- 基于 vLLM SPMD 模式与 HybirdEngine 的训练设计
- 提供 Ray 多节点训练流程与各规模显存需求表

## 适用场景

- 对视觉语言模型做 GRPO/LoRA 强化学习微调
- 多节点环境下训练 70B+ 大模型
- 复现 R1-V 等多模态推理项目的基线实验

## 场景标签

`强化学习` `微调` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L1: # EasyR1: An Efficient, Scalable, Multi-Modality RL Training Framework
> L15: This project is a clean fork of the original veRL project to support vision language models, we thank all the autho
> L17: EasyR1 is efficient and scalable due to the design of **HybirdEngine** and the latest release of **vLLM**'s SPMD mo

## 星数曲线

```mermaid
xychart-beta
    title "hiyouga/EasyR1 星数(近 19 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5220 --> 5238
    line [5222, 5223, 5222, 5223, 5222, 5221, 5224, 5226, 5225, 5226, 5227, 5226, 5227, 5229, 5232, 5234, 5235, 5236, 5237]
```

2026-12-02 5,222 → 2026-12-31 5,237（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fd96a5ead46e` · [字段定义](../../DATASET.md)*
