# 51bodila/jailbreak-ai

⭐ 414 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/51bodila/jailbreak-ai) · 个人维护

**一条命令对开源权重模型做去拒绝/去谄媚消融并生成 Ollama 模型**

基于 Heretic/Oathburn/mlx-heretic 的本地模型权重修改工具：运行方向性消融（directional ablation）移除开源权重模型的拒绝行为、AI 陈词或谄媚表达，全程无训练、本地执行。自动检测硬件（NVIDIA CUDA / Apple Silicon MLX / Colab），用 llama.cpp 转 GGUF 并在 Ollama 中创建模型，输出前后对比 HTML 报告（拒绝数、IQ 检查、KL 散度）。内置 5 种行为预设，支持 Optuna 超参试验与早停。依赖 Python 3.9+、git、Ollama；仅作用于可下载权重的模型，不触碰云端模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令完成消融、GGUF 转换、Ollama 模型创建与 HTML 对比报告
- 硬件自动检测：CUDA 全精度/4-bit、Apple Silicon 原生 MLX、无 GPU 走免费 Colab
- 5 种行为预设：uncensor/no-slop/no-syco/terse/no-humor
- 运行前后一致性检查：20 题拒绝测试、10 题 IQ sanity check、5 项工具调用检查

## 适用场景

- 在本地对 Qwen/Llama/Gemma 等开源权重模型做去拒绝消融
- 移除模型输出中的套话、填充短语与过度赞同
- 无独立显卡时用免费 Colab T4 完成消融并下载 .gguf 导入 Ollama

## 场景标签

 · 领域:LLM 工具/模型修改

## 证据(README 行号)

> L9:  One command modifies the weights of any open-weight model locally with no training, builds an Ollama model, and gen
> L13: Remove refusals, AI slop, or sycophancy from Claude & GPT & Gemini (currently working, but please read README) + an
> L40: Needs Python 3.9 or newer, `git`, and Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "51bodila/jailbreak-ai 星数(近 20 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 35 --> 448
    line [69, 229, 261, 277, 300, 338, 351, 356, 360, 365, 377, 386, 393, 396, 399, 401, 411, 412, 414, 414]
```

2026-12-13 69 → 2027-01-02 414（+345）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `50ba8f6c0a0d` · [字段定义](../../DATASET.md)*
