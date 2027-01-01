# Mattral/FlashSpec

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Mattral/FlashSpec) · [官网](https://pypi.org/project/flashspec/) · 个人维护

**为 HuggingFace 因果语言模型提供无损投机解码推理库**

包裹现有 HuggingFace 因果 LM 与共享 tokenizer 的小型 drafter，drafter 提议 token、目标模型一次前向验证，输出与原模型分布一致（无损）。支持三种 drafter（模型 drafter、prompt lookup、复合策略）与 bandit 在线选择，CUDA 下经 Triton 编译走 static-cache CUDA-graph 快路径。附带 advisor（预测 assisted generation 是否更快）与 conformance kit（统计检验解码器无损性）两个独立工具。局限：实测仅 batch 1 单设备，仅计时过 Qwen2.5 一对模型，CPU 上记录的端到端运行慢于普通解码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无损投机解码：采样保持目标模型分布，greedy 输出一致
- 三种 drafter 与 bandit 在线选择策略（UCB1/Thompson）
- 附 advisor 与 conformance kit 两个无需引擎的独立工具
- OpenAI 兼容 HTTP 服务器与 GHCR 容器镜像

## 适用场景

- 在单卡 CUDA GPU 上以 batch 1 加速 HuggingFace 因果 LM 生成
- 检验自研投机解码器是否真正无损
- 评估 transformers assisted generation 在自己模型和提示上是否更快

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Lossless speculative decoding for HuggingFace causal language models, with a static-cache CUDA-graph fast path.
> L14: FlashSpec wraps an existing HuggingFace causal LM and a smaller drafter that shares its tokenizer: the drafter prop
> L166: |`flashspec.SpeculativeEngine`|Adaptive speculative-decoding inference engine.|

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/FlashSpec 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 30
    line [17, 22, 26, 28, 29, 28, 27, 28, 27, 25, 25]
```

2026-12-02 17 → 2027-01-01 25（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `f9f7d8eab6e5` · [字段定义](../../DATASET.md)*
