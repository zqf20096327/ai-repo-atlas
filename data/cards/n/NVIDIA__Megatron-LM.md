# NVIDIA/Megatron-LM

⭐ 18,647 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/Megatron-LM) · [官网](https://docs.nvidia.com/megatron-core/developer-guide/latest/get-started/quickstart.html) · 组织维护

**给研究/工程团队的大规模 transformer 训练库**

NVIDIA 维护的两个组件：Megatron-LM 是包含 Megatron Core 与预配置训练脚本的参考实现，面向研究团队、分布式训练学习与快速实验；Megatron Core 是可组合库，提供 transformer 构件、TP/PP/DP/EP/CP 五种并行策略、FP16/BF16/FP8/FP4 混合精度与多种模型架构，面向构建自定义训练管线的框架开发者。另提供 Megatron Bridge 做 Hugging Face 双向 checkpoint 转换，并发布基准测试与性能复现说明。要求 Python 3.12+ 与 PyTorch 2.6.0+，可经 PyPI 安装或源码构建（构建占内存大，可用 MAX_JOBS 限制并行编译）。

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

- TP/PP/DP/EP/CP 五种并行策略与 FP16/BF16/FP8/FP4 混合精度
- Megatron Bridge 提供 Hugging Face ↔ Megatron 双向 checkpoint 转换
- 发布含 DGX-GB300/GB200 配置的训练吞吐基准与复现说明
- 支持 DeepSeek-V3/V4、Qwen3、Nemotron 等模型的训练

## 适用场景

- 研究团队用预配置脚本做多 GPU 分布式预训练
- 框架开发者基于 Core 构件搭建自定义训练管线
- 在 Hugging Face 与 Megatron checkpoint 格式间转换
- 复现论文级别的 MoE 训练吞吐基准

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L13: **Megatron-LM** is a reference example that includes Megatron Core plus pre-configured training scripts, ideal for 
> L15: **Megatron Core** is a composable library with GPU-optimized building blocks for custom training frameworks. It pro

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/Megatron-LM 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 18321 --> 18661
    line [18349, 18369, 18377, 18385, 18390, 18394, 18406, 18421, 18427, 18436, 18439, 18447, 18451, 18457, 18467, 18478, 18549, 18568, 18577, 18587, 18595, 18609, 18614, 18619, 18625, 18633, 18633]
```

2026-11-08 18,349 → 2026-12-08 18,633（+284）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0de3a12881f3` · [字段定义](../../DATASET.md)*
