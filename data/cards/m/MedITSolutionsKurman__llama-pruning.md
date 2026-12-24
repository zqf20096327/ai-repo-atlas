# MedITSolutionsKurman/llama-pruning

⭐ 11 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/MedITSolutionsKurman/llama-pruning) · 组织维护

**给开发者裁剪稠密与 MoE 大模型的结构化剪枝工具包**

面向稠密与 MoE 大语言模型的结构化剪枝工具包，提供自动架构发现、激活感知宽度剪枝（含 Ridge 闭式重建）、Base-vs-Final SFT 剪枝、深度+宽度混合剪枝、logit 蒸馏恢复，以及对 NVFP4/MXFP8 量化 MoE 检查点的无损 REAP 专家切片。通过 CLI（src/main.py 与 src/moe_main.py）运行，支持 YAML 配置与网格搜索，含语料评估器与 17 个单元测试；源码经 git clone 安装，README 另发布 3 个剪枝后的模型检查点。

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

- 支持稠密 MLP 与 MoE（3D-fused 与 ModuleList）模型的自动架构发现与剪枝
- REAP 专家切片直接处理 NVFP4/MXFP8 检查点，无需反量化
- 多种剪枝打分方法（swiglu_output、OBS、Wanda、Taylor、SFT movement 等）
- 提供困惑度/KL/一致性评估与 logit 蒸馏恢复流程

## 适用场景

- 把大参数量 LLM 剪枝到能在 24 GB GPU 上运行的小尺寸
- 对微调后的模型做 SFT 保护性剪枝以保留微调能力
- 对 MoE 模型按专家数生成多个目标尺寸检查点

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: A structured pruning toolkit for **dense** and **Mixture-of-Experts (MoE)** LLMs — supporting automatic architecture
> L94: ## MoE Expert Pruning (REAP + Lossless NVFP4/MXFP8 Slicing)

## 星数曲线

```mermaid
xychart-beta
    title "MedITSolutionsKurman/llama-pruning 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-22", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-20 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cec4a091d8e0` · [字段定义](../../DATASET.md)*
