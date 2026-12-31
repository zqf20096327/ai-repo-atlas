# dev-boz/BLaMMoE

⭐ 16 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/dev-boz/BLaMMoE) · 个人维护

**让两个冻结 MoE 模型的专家跨架构交换信息的研究代码**

研究性实验仓库：在两个不共享架构与分词器的冻结 MoE 模型之间放入一个小型可训练的 latent translator（LaM），读取一个模型 routed expert 的激活并注入另一模型，双向逐 token 传递；提供 Qwen3-30B-A3B 与 Nemotron-3-Nano-30B-A3B 的 4-bit 实验、玩具级小模型实验、错误 donor 对照与 tokenizer 泄漏审计，以及展示专家路由的实时双向聊天可视化。作者声明这不是产品或新模型，只是实验；普通文本上的增益小于模型原始得分的 1%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ~29k 至数百万参数的 latent translator 跨不同 tokenizer 映射 routed expert 激活
- 错误 donor、字节边界前缀对齐与泄漏审计等对照机制
- 双向实时运行与专家路由可视化
- 第二对模型（Qwen1.5-MoE 与 OLMoE）验证可迁移性

## 适用场景

- 研究不同实验室 MoE 模型之间能否内部共享知识
- 复现跨架构专家激活迁移实验
- 可视化观察 MoE 模型内部专家路由行为

## 场景标签

 · 领域:LLM 研究/模型融合

## 证据(README 行号)

> L5: Make the experts inside two different MoE models talk to each other, without retraining either model.
> L19: What I wanted to know was whether the experts themselves could share information. Take two off-the-shelf MoEs that 
> L37: The latent translator (LaM) - a small learned model (anywhere from ~29k parameters up to a few million, depending o

## 星数曲线

```mermaid
xychart-beta
    title "dev-boz/BLaMMoE 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-31"]
    y-axis "stars" 9 --> 17
    line [10, 11, 13, 14, 15, 16, 16]
```

2026-12-14 10 → 2026-12-31 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c03e8ec4968d` · [字段定义](../../DATASET.md)*
