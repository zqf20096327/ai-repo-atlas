# NVIDIA/Megatron-LM

⭐ 18,888 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/NVIDIA/Megatron-LM) · [官网](https://docs.nvidia.com/megatron/quickstart) · 组织维护

**大规模分布式训练 transformer 模型的 GPU 优化训练框架**

NVIDIA 维护的分布式训练框架，含两个组件：Megatron-LM 是带预配置训练脚本的参考实现，面向研究团队做分布式训练学习与快速实验；Megatron Core 是可组合库，提供 transformer 构件、TP/PP/DP/EP/CP 并行策略、FP16/BF16/FP8/FP4 混合精度与模型架构，面向构建自定义训练流水线的框架开发者。Megatron Bridge 提供 Hugging Face 与 Megatron 的双向 checkpoint 转换。安装支持 PyPI 或源码编译，要求 Python 3.12+ 与 PyTorch 2.6.0+，源码编译内存不足时可用 MAX_JOBS 限制并行编译任务。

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

- 五种并行策略（TP/PP/DP/EP/CP）与 FP16/BF16/FP8/FP4 混合精度
- Hugging Face ↔ Megatron 双向 checkpoint 转换（Megatron Bridge）
- PyPI 与源码两种安装方式，NGC 容器支持
- 发布含吞吐量与系统配置的性能基准数据

## 适用场景

- 研究团队训练大规模 transformer 语言模型
- 框架开发者基于 Megatron Core 构件搭建自定义训练流水线
- 将 Hugging Face 模型转换后做分布式预训练或后训练
- 复现官方发布的训练吞吐量基准

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3:  GPU-optimized library for training transformer models at scale
> L15: **Megatron Core** is a composable library with GPU-optimized building blocks for custom training frameworks. It pro
> L13: **Megatron-LM** is a reference example that includes Megatron Core plus pre-configured training scripts, ideal for 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Megatron-LM 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 18516 --> 18921
    line [18549, 18568, 18577, 18587, 18595, 18609, 18614, 18619, 18625, 18633, 18647, 18670, 18682, 18689, 18725, 18748, 18770, 18782, 18799, 18811, 18816, 18827, 18846, 18863, 18869, 18880, 18888]
```

2026-11-27 18,549 → 2026-12-26 18,888（+339）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5b5f337261ca` · [字段定义](../../DATASET.md)*
