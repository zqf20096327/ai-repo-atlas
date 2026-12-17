# NVIDIA/Megatron-LM

⭐ 18,799 · Python · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/NVIDIA/Megatron-LM) · [官网](https://docs.nvidia.com/megatron/quickstart) · 组织维护

**面向研究团队与框架开发者的分布式大模型训练库**

仓库含两个组件：Megatron-LM 为附带预配置训练脚本的参考实现，适合研究团队做分布式训练学习与快速实验；Megatron Core 为可组合的 GPU 优化构件库，提供 transformer 构件、五种并行策略（TP/PP/DP/EP/CP）与 FP16/BF16/FP8/FP4 混合精度支持。Megatron Bridge 提供 Hugging Face 与 Megatron 检查点的双向转换及训练配方。通过 PyPI 或源码安装，兼容 Python 3.12+ 与 PyTorch 2.6.0+，另提供 NGC 容器。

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

- TP、PP、DP、EP、CP 五种并行策略
- FP16/BF16/FP8/FP4 混合精度支持
- Hugging Face ↔ Megatron 检查点双向转换
- 覆盖 MoE、多模态、强化学习等架构

## 适用场景

- 在多 GPU 集群上预训练大语言模型
- 构建自定义分布式训练框架
- 学习分布式训练并进行快速实验
- 将 Hugging Face 模型转入 Megatron 训练流程

## 场景标签

`模型训练` `强化学习` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L13: **Megatron-LM** is a reference example that includes Megatron Core plus pre-configured training scripts, ideal for 
> L15: **Megatron Core** is a composable library with GPU-optimized building blocks for custom training frameworks. It pro

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Megatron-LM 星数(近 26 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 18392 --> 18817
    line [18427, 18436, 18439, 18447, 18451, 18457, 18467, 18478, 18549, 18568, 18577, 18587, 18595, 18609, 18614, 18619, 18625, 18633, 18647, 18670, 18682, 18689, 18725, 18748, 18770, 18782]
```

2026-11-18 18,427 → 2026-12-17 18,782（+355）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `d68c714c1205` · [字段定义](../../DATASET.md)*
