# Mattral/FlashSpec

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/Mattral/FlashSpec) · [官网](https://pypi.org/project/flashspec/) · 个人维护

**为开发者检测投机解码是否保持模型输出分布**

FlashSpec 是一个 Python 包，包含三个组件：conformance kit（在可精确计算分布的小模型上运行解码器，用统计检验判断投机解码采样是否符合目标模型分布）、advisor（重放 transformers assisted generation 以预测各 draft-length 设置的加速比）和 engine（包装 HuggingFace 因果 LM 与共享分词器的 drafter，实现单卡 batch 1 的无损投机解码，附 OpenAI 兼容 HTTP 服务器）。README 明确记录已复现 SGLang 1.0.1 的分布偏差 bug，且 engine 与 advisor 仅修 bug、不计划新功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- conformance kit 在可精确计算分布的小模型上统计检验解码器输出分布
- 支持测试 transformers assisted generation、vLLM 与 SGLang 及自定义解码器
- engine 提供模型 drafter、prompt lookup 与 composite/bandit 三类无损 draft 策略
- advisor 在用户自己的 prompts 上预测 assisted generation 是否更快

## 适用场景

- 验证 vLLM/SGLang 等引擎的投机解码实现是否偏离目标模型分布
- 决定在自己的模型与 prompts 上是否启用 transformers assisted generation
- 单卡 batch 1 场景下为 HuggingFace 模型加速解码

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Speculative decoding should give the same output distribution as sampling from the target model alone. A wrong samp
> L99: The engine wraps an existing HuggingFace causal LM and a smaller drafter that shares its tokenizer: the drafter pro
> L101: The measured scope is one Colab Tesla T4 running `Qwen/Qwen2.5-1.5B-Instruct` verified by `Qwen/Qwen2.5-0.5B-Instr

## 星数曲线

```mermaid
xychart-beta
    title "Mattral/FlashSpec 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 30
    line [17, 22, 26, 28, 29, 28, 27, 28, 27, 25, 25]
```

2026-12-03 17 → 2027-01-02 25（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `724d5a0037f7` · [字段定义](../../DATASET.md)*
