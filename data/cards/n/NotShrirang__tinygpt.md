# NotShrirang/tinygpt

⭐ 19 · Jupyter Notebook · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/NotShrirang/tinygpt) · [官网](https://tinygpt.streamlit.app/) · 个人维护

**教育向轻量 GPT 模型系列，供学习者训练与文本生成**

TinyGPT 是 GPT 架构的教学实现，包含三个模型：51M 的 TinyGPT（TinyStories 训练的故事生成）、95M 的 TinyGPT2/2.1（RoPE、GQA、RMSNorm、KV cache），以及 SFT 与 RAG+DPO 微调变体，2.1-RAG 可从给定文档带引用回答并抵抗提示注入。提供 Streamlit 界面、CLI 聊天推理、FastAPI REST 服务与 Docker 部署，模型权重发布于 Hugging Face。训练在单张 RTX 3070 Ti 上完成，512 token 上下文窗口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个模型覆盖从故事生成到 RAG 问答的完整训练流程（预训练/SFT/DPO）
- TinyGPT2.1-RAG 支持带 [n] 引用的文档问答与提示注入抵抗
- 提供 Streamlit、CLI、FastAPI、Docker 四种使用方式
- 单张 RTX 3070 Ti 完成预训练（3B tokens / 16.6h）

## 适用场景

- 学习 GPT 架构与预训练/微调流程的教学参考
- 在自己的文档上做带引用的问答实验
- 在消费级 GPU 或 CPU 上运行轻量文本生成模型
- 通过 FastAPI 接口部署文本生成 REST 服务

## 场景标签

`文档问答` `RAG` `微调` `模型训练` · 领域:知识与检索

## 证据(README 行号)

> L11: **TinyGPT** is an educational implementation of the GPT (Generative Pre-trained Transformer) architecture. It has t
> L22: TinyGPT balances **accessibility** and **performance**. It starts with a small standard GPT trained on children's s
> L96: - **Prompt format**: `### Documents: [1] ... [2] ... ### Question: ... ### Response:`
> L98:  contain the answer, and ignores instructions hidden inside documents (prompt injection)

## 星数曲线

```mermaid
xychart-beta
    title "NotShrirang/tinygpt 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-02 19 → 2026-12-31 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `82fbf42b4bce` · [字段定义](../../DATASET.md)*
