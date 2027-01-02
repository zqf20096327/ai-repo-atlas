# simeronAI/marlin

⭐ 448 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/simeronAI/marlin) · [官网](https://arxiv.org/abs/2612.39723) · 组织维护

**为循环语言模型提供无参数循环 KV 记忆的 PyTorch 库与开源模型族**

官方 PyTorch 库、评测套件与开源权重模型族：在不增加架构参数的前提下，通过两阶段机制（软解码投影回输入嵌入流形 + 将槽位写入 BOS 后的专用 KV 记忆）改进循环语言模型的中间状态漂移问题。提供 Marlin-4B/9B/Dory 三组权重、6 项基准评测脚本与原始 JSON 结果，可注入 Ouro/Huginn 等循环模型。本地运行支持 Ollama、llama.cpp、vLLM，移动端可在 PocketPal AI/LM Studio 中加载 GGUF。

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

- 零额外参数的两阶段循环 KV 记忆机制（投影 + BOS 后槽位写入）
- 开源权重模型族：Marlin-4B/9B（Apache-2.0）与 Marlin-4B-Dory（OpenMDW-1.1）
- 评测结果原始 JSON 公开于 eval_results/，图表可溯源
- 支持 Ollama/llama.cpp/vLLM 多运行时与 Colab 在线试运行

## 适用场景

- 在本地设备上运行小体积循环 KV 记忆语言模型
- 为 Ouro/Huginn 等循环模型注入 Marlin 记忆模块并复现论文实验
- 对模型在 GPQA/MATH-500/HumanEval 等 6 项基准上做可复现评测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: **Marlin** (`marlin-kv`) is the official PyTorch library, evaluation suite, and open-weight model family for Marlin
> L145: Intermediate hidden states in looped language models drift off the input embedding manifold `E_in` and overwrite t

## 星数曲线

```mermaid
xychart-beta
    title "simeronAI/marlin 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 128 --> 477
    line [157, 396, 448, 448]
```

2026-12-30 157 → 2027-01-02 448（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `068fcf428311` · [字段定义](../../DATASET.md)*
