# InternLM/xtuner

⭐ 5,228 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/InternLM/xtuner) · [官网](https://xtuner.readthedocs.io/zh-cn/latest/) · 组织维护 · 中文 README

**面向超大规模 MoE 模型的 LLM 训练引擎**

XTuner V1 是专为超大规模 MoE 模型设计的下一代 LLM 训练引擎，不依赖传统 3D 并行架构，面向学术研究中的主流 MoE 训练场景。核心机制包括 Dropless 训练（无需专家并行即可训练 200B 级模型）、基于内存优化的长序列支持（64k 序列长度）、以及与推理框架的集成。Roadmap 覆盖预训练、指令微调与强化学习，并重点关注 Ascend NPU 优化。以 PyPI 包发布，Apache 2.0 许可。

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

- Dropless 训练：无需专家并行训练 200B 级 MoE 模型
- 支持 64k 序列长度训练与 DeepSpeed Ulysses 序列并行
- 已实现多模态预训练、SFT 与 GRPO 强化学习
- 与 LMDeploy 推理框架集成，vLLM/SGLang 在路线图中

## 适用场景

- 训练或微调 200B 以上规模的 MoE 大模型
- 多模态视觉-语言模型的预训练与监督微调
- 对 LLM 执行 GRPO 等强化学习训练
- 在 Ascend NPU 上开展大模型训练

## 场景标签

`多模态` `微调` `模型训练` `强化学习` · 领域:感知与多模态

## 证据(README 行号)

> L30: XTuner V1 is a next-generation LLM training engine specifically designed for ultra-large-scale MoE models. Unlike t
> L52: XTuner V1 is committed to continuously improving training efficiency for pre-training, instruction fine-tuning, and

## 星数曲线

```mermaid
xychart-beta
    title "InternLM/xtuner 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 5221 --> 5231
    line [5222, 5223, 5222, 5223, 5224, 5222, 5223, 5224, 5225, 5224, 5225, 5228, 5229, 5230, 5228, 5228]
```

2026-12-02 5,222 → 2026-12-31 5,228（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `72fef6abe286` · [字段定义](../../DATASET.md)*
