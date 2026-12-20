# Mattral/FlashSpec

⭐ 28 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Mattral/FlashSpec) · [官网](https://pypi.org/project/flashspec/) · 个人维护

**为 HuggingFace 因果语言模型提供无损投机解码加速的库**

Python 库，封装已有 HuggingFace 因果 LM 与共享分词器的小型 drafter：drafter 提议 token，目标模型一次前向验证，输出保持目标模型自身分布（采样）或一致 token（贪心）。提供三种 drafter（模型 drafter、prompt lookup、composite）与 bandit 在线选择策略，附带静态缓存 CUDA-graph 编译快路径、OpenAI 兼容 HTTP 服务器、无需引擎的 advisor 测速工具与无损性一致性检验套件。测量范围限于 Tesla T4 上 Qwen2.5-1.5B/0.5B 模型对，batch 1、单设备；CPU 更慢，batch>1 与其他模型对未测量。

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

- 无损投机解码：采样保持模型分布，贪心输出与原模型一致
- 三种 drafter 与 UCB1/Thompson bandit 在线选择策略
- advisor 工具预测 assisted generation 是否更快，conformance kit 检验无损性
- 提供 OpenAI 兼容服务器与 GHCR 容器镜像

## 适用场景

- 在单张 CUDA GPU 上以 batch 1 加速 HuggingFace 因果 LM 推理
- 代码编辑、引用等可复用 prompt 内容的场景用内置 prompt lookup drafter 免第二个模型
- 评估自家投机解码器是否无损、transformers 辅助生成是否划算

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Lossless speculative decoding for HuggingFace causal language models, with a static-cache CUDA-graph fast path.
> L14: FlashSpec wraps an existing HuggingFace causal LM and a smaller drafter that shares its tokenizer: the drafter prop
> L166: |`flashspec.SpeculativeEngine`|Adaptive speculative-decoding inference engine.|

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/FlashSpec 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20"]
    y-axis "stars" 16 --> 30
    line [17, 22, 26, 28, 29, 28, 27, 28, 28]
```

2026-11-21 17 → 2026-12-20 28（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b58b60ad7033` · [字段定义](../../DATASET.md)*
