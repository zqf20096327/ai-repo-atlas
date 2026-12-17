# yanghu819/loopbridge

⭐ 5 · Python · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/yanghu819/loopbridge) · 个人维护

**循环语言模型的预填充/解码循环数解耦适配器，含训练评测代码**

LoopBridge 是一篇论文配套的完整开源实现：提出可折叠 KV 适配器，将循环语言模型的预填充深度 m 与解码深度 n 解耦（m>n），适配器仅占参数量 0.017–2.4%，预填充后折叠进 KV 缓存，不改变原始解码速度。仓库发布训练与评估代码（ouro/、inkling/）、Day-0 vLLM 多轮服务脚本、逐条评测与计时日志、1,424 断言的复现验证器，以及 Hugging Face/ModelScope 上的 24 个 checkpoint 和 9 个数据集。面向推理效率研究者与工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可折叠 Prompt KV 桥接适配器（r=0），预填充后一次折叠，零解码开销
- 支持 26.4B sparse-MoE 与 Ouro/Ouro-Thinking/Lev/Inkling-2-Mini 多个模型
- Day-0 vLLM 下 Policy I-exact 多轮 APC 服务（94–96% 前缀命中率）
- 提供 0-diff 论文复现验证器与全部原始评测日志

## 适用场景

- 研究循环深度模型预填充与解码循环数的非对称配置
- 在 vLLM 中部署低解码深度、保精度的循环模型服务
- 复现论文中的基准评测与吞吐计时结果

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L12: Looped language models run the same loop count for prompt prefill and token decode—even though prefill takes **<3%*
> L14: > **Fully Open-Source in this Repo (MIT):** Every piece of LoopBridge is publicly released—full training & evaluati
> L76: 1. **Foldable Prompt KV Bridge (`r=0`).** The frozen backbone runs *m* prefill loops; lightweight cross-loop KV pro

## 星数曲线

```mermaid
xychart-beta
    title "yanghu819/loopbridge 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-14", "2026-12-17"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-05 3 → 2026-12-17 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d5ebe5a4c268` · [字段定义](../../DATASET.md)*
