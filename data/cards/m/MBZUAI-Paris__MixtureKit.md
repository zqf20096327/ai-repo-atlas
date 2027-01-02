# MBZUAI-Paris/MixtureKit

⭐ 43 · Python · BSD-3-Clause · 推送 2026-12-29 · [GitHub](https://github.com/MBZUAI-Paris/MixtureKit) · [官网](https://mbzuai-paris.github.io/MixtureKit/) · 组织维护

**给LLM开发者：把已有微调模型与LoRA组合成MoE并导出**

面向持有微调模型与LoRA适配器的开发者的MoE组合框架：支持Traditional/BTX/BTS三种组合方式、LoRA零落盘合并、稠密模型上采样为细粒度MoE、保留视觉塔的VLM组合；提供Ridge/Prototype路由校准、SFT训练、Delta-SVD压缩、专家增删、量化审计，以及MixtureKit Studio实时路由可视化与SteerMoE推理时引导。合并结果原生导出GGUF/vLLM/MLX，可脱离本库独立加载。以PyPI包与CLI提供，BSD-3-Clause许可，发表于ACL 2026 Demo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将现有微调模型与LoRA适配器组合为MoE模型
- Ridge校准与SFT路由训练（含DeepSeek-V3偏置）
- MixtureKit Studio 60fps路由可视化与SteerMoE引导
- 原生导出GGUF/vLLM/MLX，合并模型无本库依赖

## 适用场景

- 把多个领域微调模型合并成一个MoE模型
- 训练并校验MoE路由器，可视化token路由行为
- 将合并结果导出为GGUF供本地推理
- 无GPU环境下通过Studio Demo检查路由

## 场景标签

`微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5:  Turn the fine-tuned models and LoRA adapters you already have into one Mixture-of-Experts model.
> L27:   B --> C["Calibrate / Train<br/>Ridge · SFT · DeepSeek-V3 Bias"]
> L61: ## Supported Models & Runtimes

## 星数曲线

```mermaid
xychart-beta
    title "MBZUAI-Paris/MixtureKit 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2026-12-26", "2027-01-02"]
    y-axis "stars" 40 --> 44
    line [41, 42, 43, 43]
```

2026-12-04 41 → 2027-01-02 43（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `7f752d1fc68d` · [字段定义](../../DATASET.md)*
