# jiteshgurav/asof

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/jiteshgurav/asof) · 个人维护

**LLM 记忆审计与遗忘测试库：测量模型记住了什么并测试能否使其遗忘**

对应论文《Easy to Learn, Hard to Forget》的代码库，分两部分：unlearning 部分在冻结模型的前馈神经元上拟合乘性门控，使其在不改变权重的情况下遗忘，并用四格 name test 区分真遗忘与仅隐藏；auditing 部分对任意可调用模型做召回探针审计、剔除已记忆条目的回测，并输出报告。以 Python 包 asof-llm 发布，通过 pip 安装，提供 notebook、CLI demo 与多类模型适配器（OpenAI 兼容端点、Anthropic 风格端点、本地 transformers 模型）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冻结模型上的门控遗忘机制，不改变任何权重，可用 lab.reset() 恢复
- 四格 name test 以纯前向传播区分内容级遗忘与名字过滤
- 审计流程输出召回率、记忆是否影响估计、预防措施效果与回测价值
- 支持 OpenAI 兼容端点、Anthropic 风格端点与本地 transformers 模型三种适配器

## 适用场景

- 审计模型是否记住了过去的结果并影响回测
- 评估 unlearning 基准通过者是真遗忘还是隐藏
- 在不改权重的前提下让模型遗忘指定条目

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L10: |**Unlearning**|Gates that make a frozen model forget without changing a weight, the ladder of controls used to fit
> L11: |**Auditing**|A recall probe and a set of precautions for any model you can call, a backtest with the remembered it

## 星数曲线

```mermaid
xychart-beta
    title "jiteshgurav/asof 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `804ac664fd86` · [字段定义](../../DATASET.md)*
