# AEON-7/Ornith-1.0-35B-AEON-Ultimate-Uncensored

⭐ 91 · Shell · 推送 2026-11-13 · [GitHub](https://github.com/AEON-7/Ornith-1.0-35B-AEON-Ultimate-Uncensored) · [官网](https://huggingface.co/AEON-7/Ornith-1.0-35B-AEON-Ultimate-Uncensored-BF16) · 个人维护

**Ornith-1.0-35B 的去审查量化版本，供 vLLM 部署者使用**

基于 deepreinforce-ai/Ornith-1.0-35B 的去审查（abliterated）权重发布：通过 abliterix v1.9 的专家级消融流程移除拒绝行为，随附验证数据（80 条有害提示 0 拒绝、agentic pass@1 与基座一致）。提供 BF16（约 66 GB）与 NVFP4（约 23.7 GB，Blackwell 架构）两个权重版本，README 给出 vLLM serve 命令、DGX Spark 上的吞吐基准，并声明 FP8 在该混合架构上不可行。附用户责任与仲裁条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 BF16 与 NVFP4 两种权重格式，NVFP4 约 23.7 GB
- 声明 0/80 拒绝、agentic pass@1 0.833 与基座一致
- 256 专家 MoE，256K 上下文，支持视觉与工具调用
- README 提供 vLLM serve 部署命令与采样参数

## 适用场景

- 在 vLLM 上部署去审查的 35B agentic-coding 模型
- Blackwell/GPU10 环境下使用 NVFP4 量化权重推理
- 需要 256K 上下文与视觉输入的本地部署

## 场景标签

`编码 Agent` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L5: Uncensored / abliterated build of `deepreinforce-ai/Ornith-1.0-35B`, DeepReinforce's SOTA agentic-coding MoE — **ref
> L16: - Hybrid `qwen3_5_moe`: 40 layers (30 GatedDeltaNet + 10 full-attn), 256 experts + shared (A3B), vision, 256K ctx, 
> L46: ## Quickstart (vLLM)

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/Ornith-1.0-35B-AEON-Ultimate-Uncensored 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-26"]
    y-axis "stars" 89 --> 92
    line [90, 91, 91]
```

2026-12-16 90 → 2026-12-26 91（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `969f47da20a4` · [字段定义](../../DATASET.md)*
