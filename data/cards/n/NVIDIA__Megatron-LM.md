# NVIDIA/Megatron-LM

⭐ 18,949 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/NVIDIA/Megatron-LM) · [官网](https://docs.nvidia.com/megatron/quickstart) · 组织维护

**面向研究团队与框架开发者的分布式大模型训练库**

仓库包含两个组件：Megatron-LM 为附带预配置训练脚本的参考实现，面向研究团队、学习分布式训练与快速实验；Megatron Core 为可组合库，提供 transformer 构件、TP/PP/DP/EP/CP 并行策略、FP16/BF16/FP8/FP4 混合精度与模型架构，供框架开发者与 ML 工程师构建自定义训练流水线。Megatron Bridge 提供 Hugging Face 与 Megatron checkpoint 双向转换及生产级配方。要求 Python 3.12+ 与 PyTorch 2.6.0+，可经 PyPI 安装或源码构建（源码构建占内存较高，可用 MAX_JOBS 限制并行编译）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 19,343 位贡献者
- 涨星:近 1 天 **+11**(自 20261016 起算)
- 安装:pypi 包 `megatron-core` 月下载 357,313

## 能力要点

- TP/PP/DP/EP/CP 五种并行策略的 GPU 优化构件
- FP16/BF16/FP8/FP4 混合精度支持
- Megatron Bridge 提供 Hugging Face ↔ Megatron checkpoint 双向转换
- 发布训练吞吐基准结果与复现说明

## 适用场景

- 研究团队开展大规模分布式预训练与后训练实验
- 框架开发者基于 Megatron Core 构建自定义训练框架
- 在 Hugging Face 与 Megatron 之间转换模型 checkpoint
- 在 DGX 类集群上复现已发布的训练吞吐基准

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L15: **Megatron Core** is a composable library with GPU-optimized building blocks for custom training frameworks. It pro
> L13: **Megatron-LM** is a reference example that includes Megatron Core plus pre-configured training scripts, ideal for 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Megatron-LM 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18575 --> 18983
    line [18609, 18614, 18619, 18625, 18633, 18647, 18670, 18682, 18689, 18725, 18748, 18770, 18782, 18799, 18811, 18816, 18827, 18846, 18863, 18869, 18880, 18888, 18889, 18903, 18932, 18949, 18949]
```

2026-12-03 18,609 → 2027-01-02 18,949（+340）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `fcd316856b9a` · [字段定义](../../DATASET.md)*
