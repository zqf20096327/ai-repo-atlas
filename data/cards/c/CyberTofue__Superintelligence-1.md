# CyberTofue/Superintelligence-1

⭐ 430 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/CyberTofue/Superintelligence-1) · 个人维护

**72.9M 参数小规模推理语言模型的训练与推理套件**

开源的 72.9M 参数 decoder-only transformer 语言模型及其完整训练流水线：涵盖预训练、SFT、推理 RL（SAPO/Dr. GRPO/DAPO）与多轮对话 polish 四个阶段，使用 Phi-3 tokenizer 与 20B token 数据训练。模型支持推理时通过 system prompt 控制 reasoning effort（none/low/medium/high），原生 KV cache，并提供 Hugging Face 权重导出与预量化 GGUF 权重（需专用分支的 llama.cpp 运行）。代码为 Apache-2.0，训练数据含各自上游许可。README 自述定位为 sub-100M 规模的数学/科学推理研究模型，非通用模型。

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

- 四阶段训练流水线：预训练、SFT、推理 RL、多轮 polish，各阶段独立脚本
- 推理时 system prompt 控制 reasoning effort（none/low/medium/high）
- 单 GPU 与 torchrun DDP 多 GPU 训练支持
- 提供 HF 格式导出与 F16/Q8_0/Q4_K_M GGUF 量化权重

## 适用场景

- 在小模型规模上复现数学/科学推理基准评测
- 研究小模型的 SFT 与可验证奖励 RL 训练流程
- 在本地通过 llama.cpp 运行量化版本进行推理

## 场景标签

`模型训练` `强化学习` `模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L7:  72.9M SOTA frontier reasoning language model.
> L16:  Superintelligence 1 is a 72.9M-parameter frontier reasoning language model trained on just 20B tokens . It sets th
> L96: ## Quickstart

## 星数曲线

```mermaid
xychart-beta
    title "CyberTofue/Superintelligence-1 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 95 --> 460
    line [125, 282, 416, 430]
```

2026-12-27 125 → 2026-12-31 430（+305）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `5da2bc0051f5` · [字段定义](../../DATASET.md)*
