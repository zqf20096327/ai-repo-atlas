# INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_3

⭐ 5 · 推送 2026-12-15 · [GitHub](https://github.com/INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_3) · [官网](https://huggingface.co/collections/InterpreticAI/qwen4-35b-a3b-uncensored-v3-3) · 组织维护

**移除政治审查的 Qwen4-35B-A3B 开放权重模型**

基于 Qwen4-35B-A3B（MoE 架构，35B 参数、3B 激活）的去审查版本，移除政治性拒绝行为，包括追问轮次与开启 thinking 时的回避。权重以 BF16/FP8/NVFP4/GGUF/MLX 多种格式发布在 Hugging Face，Apache 2.0 许可。README 给出与原模型在拒绝率、立场、宣传性等指标上的对比数据，并提供 vLLM 与 llama.cpp 的启动命令；评估覆盖中文政治问题与英文宣传提示，README 提示答案不保证事实正确，需独立核验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 移除政治审查，多轮对话与 thinking 开启时直接回答
- 提供 BF16/FP8/NVFP4/GGUF/MLX 多种量化格式权重
- 支持 vLLM、SGLang、llama.cpp、LM Studio、mlx-lm 运行
- 保留原模型 tokenizer、聊天模板、1M 上下文与 MTP

## 适用场景

- 本地运行支持政治议题直接作答的对话模型
- 以 vLLM 或 llama.cpp 部署 35B MoE 权重
- 研究中文政治性拒绝与立场行为

## 场景标签

 · 领域:LLM 模型权重

## 证据(README 行号)

> L5: Qwen4-35B-A3B with its political censorship removed, including in follow-up turns and with thinking on. 35B paramete
> L33: |Format|Size|Runtime|

## 星数曲线

```mermaid
xychart-beta
    title "INTERPRETIC/Qwen4-35B-A3B-Uncensored-v3_3 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-13 3 → 2026-12-25 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `213ca31cfb43` · [字段定义](../../DATASET.md)*
