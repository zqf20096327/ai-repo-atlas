# dennishenle/fullstack-gpt

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/dennishenle/fullstack-gpt) · 个人维护

**从零用纯 PyTorch 构建并训练 ~176M GPT 的学习项目**

端到端覆盖 tokenizer（tiktoken cl100k_base）、数据管道（FineWeb-Edu 2B tokens）、预训练、SFT（smol-smoltalk）、评测与部署的学习型工程：约 176M 参数的 decoder-only 模型，含 12 层默认配置、uint32 mmap 分片、无 KV cache 的生成实现；模型可导出为与 llama.cpp llama 布局匹配的 GGUF（含 RoPE 配对、pre-tokenizer 等 5 处坑位修正与 parity 校验），已发布 HF Hub。作者标注单张 RTX 5090（32 GB）约 1 天可完成，冒烟测试可跑 CPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 PyTorch 从零实现 176M decoder-only GPT，含预训练、SFT、评测、部署全链路
- GGUF 导出与 llama.cpp 的 parity 校验（f32 误差 1.6e-5，f16 默认，q8_0 可选）
- 文档化的工程取舍：SoftMax 注意力经 SDPA 到 FA2、文档边界软切分、无 KV cache
- 开源已发布的 Hugging Face 模型与模型卡（Apache-2.0）

## 适用场景

- 按里程碑学习小型 LLM 从数据到部署的完整流程
- 复现训练并在本地 GPU 上跑通预训练与 SFT
- 参考 GGUF 导出与 llama.cpp 对齐的实现细节

## 场景标签

`模型训练` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A decoder-only GPT built end-to-end (tokenizer → data pipeline → model → training → eval → Hugging Face deploy) as a
> L5: **Published model:** huggingface.co/d3n0153/fullstack-gpt — the chat-tuned GGUF (f16) from the smol-smoltalk SFT run

## 星数曲线

```mermaid
xychart-beta
    title "dennishenle/fullstack-gpt 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8034db80d875` · [字段定义](../../DATASET.md)*
