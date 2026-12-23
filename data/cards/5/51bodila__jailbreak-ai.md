# 51bodila/jailbreak-ai

⭐ 377 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/51bodila/jailbreak-ai) · 个人维护

**一条命令对开源权重模型做定向消融并生成 Ollama 模型**

基于 Heretic/Oathburn/mlx-heretic 的本地工具：自动检测硬件（CUDA/MLX/Colab），对 Hugging Face 或本地权重的开源模型运行 Optuna 优化的定向消融，去除拒绝行为、AI 套话或谄媚表达，输出 GGUF 并在 Ollama 中构建模型。生成修改前后对比的 HTML 报告，含拒绝计数、IQ 检查与 KL 散度。要求 Python 3.9+、git 与 Ollama；仅作用于可下载权重的模型，不接触云端模型。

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

- 一条命令完成消融、GGUF 转换与 Ollama 模型构建
- 自动硬件检测：NVIDIA CUDA、Apple Silicon MLX 或免费 Colab 路径
- 内置 5 种行为预设（uncensor/no-slop/no-syco/terse/no-humor）与自定义预设 JSON
- 修改前后对比报告：20 题拒绝测试、10 题 IQ 检查、5 题工具调用检查

## 适用场景

- 对本地开源模型做拒绝行为削减并生成对比报告
- 去除生成文本中的套话或过度赞同表达
- 无独立显卡时通过免费 Colab T4 完成消融并导出 GGUF

## 场景标签

 · 领域:LLM 工具/模型修改

## 证据(README 行号)

> L9:  One command modifies the weights of any open-weight model locally with no training, builds an Ollama model, and gen
> L13: Remove refusals, AI slop, or sycophancy from Claude & GPT & Gemini (currently working, but please read README) + an
> L32: Open-weight models only: models whose weights you can download, such as Qwen, Llama, Gemma, or Mistral. Nothing her

## 星数曲线

```mermaid
xychart-beta
    title "51bodila/jailbreak-ai 星数(近 11 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 39 --> 407
    line [69, 229, 261, 277, 300, 338, 351, 356, 360, 365, 377]
```

2026-12-13 69 → 2026-12-23 377（+308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a247d97b56e4` · [字段定义](../../DATASET.md)*
