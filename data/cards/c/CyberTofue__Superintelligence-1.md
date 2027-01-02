# CyberTofue/Superintelligence-1

⭐ 439 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/CyberTofue/Superintelligence-1) · 个人维护

**面向数学/科学推理的 72.9M 参数开源推理语言模型**

发布 72.9M 参数 decoder-only transformer（ReasoningLMForCausalLM），在 20B token 上完成预训练、SFT 与推理强化学习（SAPO/Dr. GRPO/DAPO），提供从预训练到 RL 的完整训练脚本与 lm-eval 复现流程。推理时通过系统提示控制推理深度（none/low/medium/high）。权重以 Hugging Face 格式与 GGUF 量化版发布，代码 Apache-2.0；定位为 sub-100M 规模的研究模型，非通用助手。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段训练管线：预训练、SFT、推理 RL、多轮 polish + 二轮 RL
- 系统提示控制推理深度（none/low/medium/high）与预算奖励
- 提供 lm-eval 基准复现命令与完整提示模板
- GGUF 量化权重（F16/Q8_0/Q4_K_M）可经定制 llama.cpp 分支运行

## 适用场景

- 研究小规模推理模型的训练与 RL 方法
- 复现并核对 GSM8K/MATH-500 等基准分数
- 在本地通过 llama.cpp 分支运行量化模型

## 场景标签

`模型训练` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7:  72.9M SOTA frontier reasoning language model.
> L77: - 72.9M parameter deep-and-thin decoder-only transformer (20 layers, d_model 512, 8Q/2KV GQA, 2048 context)
> L91: 3. **Reasoning RL**: budget-aware SAPO (Soft Adaptive Policy Optimization) + Dr. GRPO + DAPO (smooth asymmetric tem

## 星数曲线

```mermaid
xychart-beta
    title "CyberTofue/Superintelligence-1 星数(近 6 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 94 --> 470
    line [125, 282, 416, 430, 439, 439]
```

2026-12-27 125 → 2027-01-02 439（+314）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `94ce55aff8c3` · [字段定义](../../DATASET.md)*
