# abhishek085/open-spark-jev

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/abhishek085/open-spark-jev) · 个人维护

**在 DGX Spark 上本地运行的轻量开源决策模型：输入状态，输出结构化决策与概率**

受 TypeSafe 的 Jev 与 System One 启发的独立开源实现，模型名 spark-s1，基于 Qwen3.5-4B + LoRA 微调。与生成文本不同，输入一个状态与多组类型化问题（Choice/Score/Noul），通过限制首 token 词表为选项标签，输出结构化决策、概率分布与置信度，并提供温度校准。内置工具调用安全网关（/v1/gate）、Decision Lab 演示页与 playground。训练数据 11,792 行、49 个任务包，项目自述为早期阶段，性能因任务族差异大。需要 GPU，DGX Spark 上实测，其他 GPU 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 首 token 选项限制 + 温度校准，返回结构化决策与概率分布而非文本
- 三种决策原语：Choice（多选）、Score（量表）、Noul（布尔判定）
- v6 与 v8-nvfp4 两版模型，nvfp4 量化版延迟 53.3 ms
- 附 Decision Lab 与 playground 两个本地演示页面，无模型时使用录制输出

## 适用场景

- 判断 agent 的工具调用是否安全（allow/ask/deny 网关）
- 支持工单分类、紧急度评分、检索路由、SQL 安全检查等决策点
- 为 agent harness 提供守门/路由/上下文排序等小模型决策站点

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L21: **Open Spark Jev** is an independent, open-source implementation inspired by TypeSafe's Jev and System One, built f
> L29: The model returns **structured decisions, probabilities, and confidence**.
> L163: **3. Restrict the possible answers.** Instead of letting the model generate arbitrary text, the logits of the next

## 星数曲线

```mermaid
xychart-beta
    title "abhishek085/open-spark-jev 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-23 26 → 2026-12-25 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `734741dc84db` · [字段定义](../../DATASET.md)*
