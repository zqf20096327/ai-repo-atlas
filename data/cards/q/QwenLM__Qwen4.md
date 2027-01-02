# QwenLM/Qwen4

⭐ 861 · 推送 2026-12-10 · [GitHub](https://github.com/QwenLM/Qwen4) · [官网](https://qwen.ai) · 组织维护 · 中文 README

**阿里通义团队 Qwen4 开源基座模型权重仓库**

Qwen4 系列开源模型的官方仓库，发布 Qwen4-35B-A3B 与架构预览版 Qwen3.8-Flash-Next（125B 总参/6B 激活的多模态 MoE 模型）。架构采用线性注意力与稀疏注意力混合、N-gram Embedding、Muon 优化器等，提供原生百万级 token 上下文窗口，面向长程 agent 任务与低推理成本场景。README 侧重架构说明、基准结果入口与权重获取方式，权重托管在 Hugging Face Hub 与 ModelScope。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 1,000,000-token 上下文窗口的混合注意力架构
- 开源权重 Qwen4-35B-A3B 与架构预览 Qwen3.8-Flash-Next
- 兼容 OpenAI/Anthropic API 规范的官方 Qwen API 入口
- 列出 transformers、llama.cpp、MLX、SGLang、vLLM 等多框架使用路径

## 适用场景

- 在本地或生产环境部署 Qwen4 模型进行推理服务
- 下载权重后在多类框架上运行文本与视觉任务
- 基于 SFT/DPO/GRPO 等方法微调模型

## 场景标签

`多模态` `微调` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L15: The Qwen4 open model series shares the architecture and training techniques of Qwen4-Max, our ultra-sparse flagship
> L46: - 2026-12-04: Qwen4-35B-A3B is now available on Hugging Face Hub and ModelScope. Read more on the model card.
> L51: The official model weights are released on:

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/Qwen4 星数(近 25 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 507 --> 888
    line [538, 572, 591, 624, 664, 694, 713, 730, 735, 743, 752, 764, 771, 783, 790, 796, 805, 811, 814, 822, 823, 830, 847, 857, 857]
```

2026-12-05 538 → 2027-01-02 857（+319）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c2cea77358e5` · [字段定义](../../DATASET.md)*
