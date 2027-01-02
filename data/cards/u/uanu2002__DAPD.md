# uanu2002/DAPD

⭐ 83 · Python · 推送 2026-12-06 · [GitHub](https://github.com/uanu2002/DAPD) · [官网](https://arxiv.org/abs/2608.01735) · 个人维护

**AAAI 2027 论文 DAPD 的官方训练实现库**

论文 Dual-Anchored Policy Distillation 的官方实现，针对策略自蒸馏中教师与学生信息不对称导致的 privilege illusion 问题，提供 DPA（双路径锚定）与 DSA（双源锚定）两个机制。仓库附论文所用 29,434 条 OpenThoughts 数学推理训练数据，基于 PEFT 适配器输出检查点，默认四进程 DeepSpeed 启动训练，依赖 PyTorch/Transformers/vLLM 等指定版本。面向复现论文实验或在自己的 problem/solution 数据上做推理后训练的研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 DPA 与 DSA 双锚定蒸馏目标（dapd/objective.py）
- 附论文使用的 29,434 条 OpenThoughts 数学训练数据
- 检查点保存为标准 PEFT 适配器，默认四进程分布式启动
- 报告 AIME24/25、HMMT25 等六个基准上 1.7B-32B 的评测结果

## 适用场景

- 复现 AAAI 2027 论文中的 DAPD 训练与评测结果
- 在自己的 problem/solution 格式数据上做推理后训练
- 研究策略自蒸馏中 privilege illusion 现象

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L24: ## Installation
> L41: ## Training
> L83: dapd/trainer.py            Training, snapshots, and rollout synchronization

## 星数曲线

```mermaid
xychart-beta
    title "uanu2002/DAPD 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-14", "2027-01-01", "2027-01-02"]
    y-axis "stars" 82 --> 86
    line [85, 84, 83, 83]
```

2026-12-07 85 → 2027-01-02 83（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `900006081ab5` · [字段定义](../../DATASET.md)*
