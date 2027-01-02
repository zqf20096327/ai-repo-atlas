# simeronAI/marlin

⭐ 466 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/simeronAI/marlin) · [官网](https://arxiv.org/abs/2612.39723) · 组织维护

**循环语言模型的免参数循环 KV 记忆库与开源模型族**

官方 PyTorch 库、评测套件与开源权重模型族：Marlin 通过两阶段机制为零外部参数——Phase 1 用 top-k 软解码将循环中间态投影回输入嵌入流形，Phase 2 将记忆槽写入 BOS 后的专用 KV 内存。提供三个开源权重模型（基于 Qwen3.5-4B/9B 与 NVIDIA Dory 2.0-4B 训练）、六个基准的原始评测 JSON（eval_results/）、PyTorch 原语（soft_decode_slots、inject_virtual_prefix）与论文实验复现脚本。Apache-2.0 为主，Dory 衍生模型沿用 OpenMDW-1.1。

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

- 零新增架构参数的两阶段 KV 记忆机制（软解码投影 + 槽位写入）
- 三个开源权重模型（4B/9B/4B-Dory）与 GGUF 量化版
- 评测原始 JSON 全部提交在 eval_results/，含论文复现脚本
- PyTorch 原语可注入 Ouro/Huginn/Dory 等循环模型

## 适用场景

- 为循环/潜推理语言模型添加循环 KV 记忆
- 在本地用 Ollama 或 llama.cpp 运行量化版模型
- 复现论文中的两跳组合泛化实验
- 在笔记本/移动端运行小体积高性能语言模型

## 场景标签

`模型评测` `模型训练` · 领域:评测与运维

## 证据(README 行号)

> L14: **Marlin** (`marlin-kv`) is the official PyTorch library, evaluation suite, and open-weight model family for Marlin
> L157: Intermediate hidden states in looped language models drift off the input embedding manifold `E_in` and overwrite t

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d5395189f6b5` · [字段定义](../../DATASET.md)*
