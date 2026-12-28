# CyberTofue/Superintelligence-1

⭐ 282 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/CyberTofue/Superintelligence-1) · 个人维护

**72.9M 参数的开源推理语言模型及训练管线**

提供 72.9M 参数、20B tokens 训练的 decoder-only transformer 模型权重，附带完整训练管线代码：预训练、SFT、推理 RL（SAPO/GRPO/DAPO）与多轮对话 polish 四个阶段。模型支持原生 <think> 推理与推理深度档位（none/low/medium/high），原生 KV-cache 与 torchrun DDP 多 GPU 训练。README 列出 GSM8K、MATH-500 等基准成绩并给出复现命令。提供 Hugging Face 权重、vLLM 插件与 GGUF 量化权重。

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

- 72.9M 参数模型权重，支持 <think> 推理与 none/low/medium/high 档位
- 完整四阶段训练管线：预训练、SFT、SAPO/Dr. GRPO/DAPO RL、多轮 polish
- 原生 KV-cache、torchrun DDP 多 GPU 支持
- 提供 vLLM 插件与 F16/Q8_0/Q4_K_M GGUF 量化权重

## 适用场景

- 在小型模型上研究数学与科学推理的训练方法
- 复现 README 列出的基准评测结果
- 通过 GGUF 量化在本地运行推理生成

## 场景标签

`模型训练` `强化学习` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7:  72.9M SOTA frontier reasoning language model.
> L51: - 72.9M parameter deep-and-thin decoder-only transformer (20 layers, d_model 512, 8Q/2KV GQA, 2048 context)

## 星数曲线

```mermaid
xychart-beta
    title "CyberTofue/Superintelligence-1 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 110 --> 297
    line [125, 282]
```

2026-12-27 125 → 2026-12-28 282（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `63ba48ac2215` · [字段定义](../../DATASET.md)*
