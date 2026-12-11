# Azimml/gptq-from-scratch

⭐ 12 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Azimml/gptq-from-scratch) · 个人维护

**从零实现 GPTQ 训练后量化的 PyTorch 学习/研究库**

以纯 PyTorch 从零实现 GPTQ 训练后量化算法（Frantar et al., 2022），不依赖外部量化库：完整实现 Hessian 近似、Cholesky 求逆与按列误差补偿，支持 GPT-2、OPT、LLaMA、Mistral、Qwen2 五种架构自动检测，以及论文中的 grouping、act-order、true-sequential 三项优化。面向量化算法学习者与研究者，提供 CLI 入口、WikiText-2 困惑度评测、42 项 pytest 测试与 GitHub Actions CI。限制：量化权重回写为浮点，不含打包存储与自定义 CUDA kernel，不产生真实推理显存节省。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从零实现完整 GPTQ 算法（Hessian 近似、Cholesky 逆、按列误差补偿）
- 支持 GPT-2/OPT/LLaMA/Mistral/Qwen2 架构自动检测，经 ArchConfig 抽象隔离
- grouping/act-order/true-sequential 三项优化经 CLI 开关启用
- 42 项离线测试，GitHub Actions 在 Python 3.10–3.12 上运行 CI

## 适用场景

- 学习 GPTQ 论文的算法细节与工程实现
- 为不同 decoder-only 模型家族复现 2/3/4-bit 量化实验
- 测量量化前后模型在 WikiText-2/C4 上的困惑度变化

## 场景标签

`模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: A clean, from-scratch implementation of the **GPTQ post-training quantization algorithm** (Frantar et al., 2022) in 
> L11: Supports **GPT-2, OPT, LLaMA, Mistral, and Qwen2** architectures with automatic detection, plus three optimization 
> L13: **What this repository implements:**

## 星数曲线

```mermaid
xychart-beta
    title "Azimml/gptq-from-scratch 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-11"]
    y-axis "stars" 9 --> 13
    line [10, 12, 12]
```

2026-12-04 10 → 2026-12-11 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `58b9dd5d79c2` · [字段定义](../../DATASET.md)*
