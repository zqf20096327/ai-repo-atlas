# ashishpatel26/Indian-Language-llm-model

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/ashishpatel26/Indian-Language-llm-model) · [官网](https://ashishpatel26.github.io/ramayana-llm/) · 个人维护

**6GB GPU 上从零训练印地语 Llama 风格模型**

以纯 PyTorch 脚本流水线从随机权重训练 Llama 架构（RoPE/SwiGLU/RMSNorm/GQA）的小型印地语模型：覆盖数据下载清洗、SentencePiece 32k 分词器训练、打包 token 流、预训练与 answer-only loss 指令微调、生成与推送到 Hugging Face Hub 八个步骤。已发布 11M–100M 共五个模型，面向想在低显存 GPU 上实践端到端预训练的开发者与研究者；README 明确说明该量级模型不可靠掌握事实。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整条流水线针对 6 GB VRAM 优化：bf16、梯度检查点、可选 8-bit AdamW、原子保存与自动续训
- SentencePiece Unigram + byte fallback 分词器，印地语 1.33 tokens/词
- 从随机初始化预训练，无预训练 checkpoint、无 Trainer 抽象
- 发布 11M/42M/100M 基座与指令微调模型，附 held-out 困惑度评测

## 适用场景

- 在笔记本 GPU 上完整跑一遍小型 LLM 预训练到 SFT 流程
- 为印地语/印度语言研究构建从零训练的语言模型基线
- 复现或扩展到其他印度语言的数据清洗与分词器训练

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L5: **Train Llama-style Hindi language models from random weights on a single 6 GB laptop GPU, then instruction-tune the
> L97: A Llama architecture (RoPE · SwiGLU · RMSNorm · GQA · tied embeddings) trained **from random weights**. It uses no 
> L105: ### 💬 Pretrain → SFT, end to end

## 星数曲线

```mermaid
xychart-beta
    title "ashishpatel26/Indian-Language-llm-model 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2de73c7eaef5` · [字段定义](../../DATASET.md)*
