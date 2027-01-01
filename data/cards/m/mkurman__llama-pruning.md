# mkurman/llama-pruning

⭐ 11 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mkurman/llama-pruning) · 个人维护

**面向模型压缩开发者的 LLM 结构化剪枝工具包**

提供对稠密与 MoE 大语言模型进行结构化剪枝的命令行工具：自动发现模型架构，支持激活感知宽度剪枝（swiglu_output、OBS、Wanda 等 11 种方法）、基于 SFT 前后权重变化的剪枝、深度+宽度混合剪枝、logit 蒸馏恢复，以及 NVFP4/MXFP8 量化 MoE 检查点的无损专家切片。经 uv 或 pip 从源码安装，通过 Python 3.13 环境运行；提供已发布的剪枝后模型检查点，可直接用于 vLLM / Transformers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 稠密与 MoE 模型的多种结构化剪枝方法（REAP、OBS、Wanda、SFT movement 等）
- NVFP4/MXFP8 量化专家的无损 safetensors 切片，无需反量化
- 多层流式剪枝支持 <5 GB RAM 处理 30B 级模型
- 附困惑度/KL 评估与 logit 蒸馏恢复，含 21 个单元测试

## 适用场景

- 把过大的稠密模型剪枝到目标宽度以适配本地 GPU
- 对量化 MoE 模型按专家数无损裁剪出多个规格
- 剪枝微调后的模型时保护 SFT 阶段获得的能力

## 场景标签

 · 领域:模型压缩/LLM 工具

## 证据(README 行号)

> L5: A structured pruning toolkit for **dense** and **Mixture-of-Experts (MoE)** LLMs — supporting automatic architecture
> L34: ## Installation
> L189: This project is licensed under the MIT License. See the LICENSE file for details.

## 星数曲线

```mermaid
xychart-beta
    title "mkurman/llama-pruning 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-01 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6af89089fd67` · [字段定义](../../DATASET.md)*
