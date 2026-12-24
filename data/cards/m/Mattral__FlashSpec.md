# Mattral/FlashSpec

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Mattral/FlashSpec) · [官网](https://pypi.org/project/flashspec/) · 个人维护

**为 HuggingFace 因果语言模型提供无损投机解码的推理加速库**

包装一个已有 HuggingFace 因果 LM 与共享 tokenizer 的小型 drafter：drafter 提议 token，目标模型一次前向验证，输出分布与目标模型一致（greedy 模式与 generate 结果一致）。支持三种 drafter（模型 drafter、prompt lookup、组合）与在线 bandit 选择；带静态缓存 CUDA-graph 编译快路径。附两个独立工具：advisor 预测 assisted generation 是否更快，conformance kit 用统计检验验证解码无损。范围限单 GPU、batch 1，不含流式与 continuous batching；仅测量过一对 Qwen 模型。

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

- 无损投机解码：采样保持目标模型分布，greedy 模式输出一致
- 三种 drafter 与 UCB1/Thompson bandit 在线选择策略
- 静态缓存 + CUDA-graph 编译快路径（Linux + Triton）
- advisor 与 conformance kit 可独立于引擎配合任意 transformers 模型使用

## 适用场景

- 单 GPU batch 1 场景下加速 HuggingFace 因果 LM 生成且保持输出无损
- 在代码编辑/引用类输出中用 prompt lookup drafter 免第二模型加速
- 检测自己实现的投机解码器是否真正无损
- 评估 transformers assisted generation 对自己的模型和提示是否更快

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Lossless speculative decoding for HuggingFace causal language models, with a static-cache CUDA-graph fast path.
> L14: FlashSpec wraps an existing HuggingFace causal LM and a smaller drafter that shares its tokenizer: the drafter prop
> L166: |`flashspec.SpeculativeEngine`|Adaptive speculative-decoding inference engine.|

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/FlashSpec 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-24"]
    y-axis "stars" 16 --> 30
    line [17, 22, 26, 28, 29, 28, 27, 28, 27, 27]
```

2026-11-25 17 → 2026-12-24 27（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `de3edc1d43c4` · [字段定义](../../DATASET.md)*
