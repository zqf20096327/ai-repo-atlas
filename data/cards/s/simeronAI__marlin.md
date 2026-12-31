# simeronAI/marlin

⭐ 396 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/simeronAI/marlin) · [官网](https://arxiv.org/abs/2612.39723) · 组织维护

**面向 looped LLM 的免参数循环 KV 记忆库与开源模型家族**

官方 PyTorch 库、评测套件与开源权重模型家族：Marlin 通过两阶段机制（top-k soft decoding 投影回输入嵌入流形 + 写入 BOS 后专用 KV 槽位）为循环语言模型增加循环 KV 记忆，零新增架构参数。提供 Marlin-4B/9B/4B-Dory 权重（Apache-2.0 / OpenMDW-1.1）、六项基准评测原始 JSON 结果、论文复现实验脚本，以及 Ollama/llama.cpp/vLLM 多运行时运行说明。面向研究循环模型与本地推理的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零新增架构参数的循环 KV 记忆（soft decoding + KV 槽位写入）
- 三个开源权重模型：Marlin-4B（Qwen3.5-4B）、Marlin-9B（Qwen3.5-9B）、Marlin-4B-Dory（NVIDIA Dory 自蒸馏）
- 评测原始 JSON 结果随仓库提交（eval_results/），可复现论文实验
- 支持 Ollama、llama.cpp、vLLM、Colab、PocketPal/LM Studio 多种运行方式

## 适用场景

- 为 looped/latent-reasoning 语言模型加入循环 KV 记忆
- 本地（Ollama/llama.cpp）运行小体积高基准成绩的模型
- 复现论文中两跳组合泛化实验
- 在手机端（PocketPal AI）加载 GGUF 权重

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L14: **Marlin** (`marlin-kv`) is the official PyTorch library, evaluation suite, and open-weight model family for Marlin
> L143: Intermediate hidden states in looped language models drift off the input embedding manifold `E_in` and overwrite t
> L105: ### Install `marlin-kv` PyTorch primitives

## 星数曲线

```mermaid
xychart-beta
    title "simeronAI/marlin 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 134 --> 419
    line [157, 396]
```

2026-12-30 157 → 2026-12-31 396（+239）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7d55904b2306` · [字段定义](../../DATASET.md)*
