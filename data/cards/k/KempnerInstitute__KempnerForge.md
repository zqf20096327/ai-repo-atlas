# KempnerInstitute/KempnerForge

⭐ 26 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/KempnerInstitute/KempnerForge) · [官网](https://kempnerinstitute.github.io/KempnerForge/) · 组织维护

**面向 AI 集群的基础模型容错分布式训练框架**

基于 PyTorch 2.12+ 的训练框架，通过 TOML 配置组织基础模型训练：架构（含 MoE 与四种 VLM 结构）、四种并行方式、优化器/调度器组合均由同一配置驱动；提供 SLURM 抢占处理、作业重提交、异步检查点与自动恢复等长时作业机制；内置激活提取钩子与注意力权重捕获以支持可解释性研究。使用需 Python 3.12+ 与 CUDA GPU，通过 uv 安装。调试配置可在无 GPU 的机器上以 CPU 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FSDP2、张量、专家、流水线四种并行方式在单一 TOML 配置中设置
- SLURM 抢占处理与被抢占作业的自动重提交、异步 DCP 检查点与自动恢复
- 激活提取钩子与注意力权重捕获，输出 .npz 供神经记录数据对比
- 支持图像与视频 VLM 训练，提供 Joint-Decoder、Cross-Attention、MoT、MoMa 四种结构

## 适用场景

- 在不同参数规模上训练同一架构以开展 scaling law 实验
- 在共享集群上运行可从抢占中恢复的长时训练作业
- 批量提取激活并与神经记录数据做表征对比分析
- 配置 dense/MoE 切换与不同路由方式做稀疏架构研究

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L11: PyTorch-native framework for fault-tolerant distributed training of foundation models on AI clusters.
> L13: ## AI / NeuroAI use cases
> L63: Prerequisites: Python ≥ 3.12 (auto-fetched by uv via `.python-version` if not present), PyTorch ≥ 2.12 (CUDA), uv.

## 星数曲线

```mermaid
xychart-beta
    title "KempnerInstitute/KempnerForge 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-24 25 → 2026-12-23 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b2b7ac692348` · [字段定义](../../DATASET.md)*
