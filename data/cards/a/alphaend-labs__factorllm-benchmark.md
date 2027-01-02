# alphaend-labs/factorllm-benchmark

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/alphaend-labs/factorllm-benchmark) · 组织维护 · 中文 README

**面向量化研究者评估 LLM 因子挖掘能力的基准套件**

随 FactorLLM 1.0 技术报告发布的评测套件，用 250 道题在三个难度层测量 LLM 的量化因子挖掘能力：Easy 层 100 题单库公式匹配（归一化或 AST 等价判分），Medium 层 100 题结构化改写，Hard 层 50 题开放式挖矿，由 LLM judge 评分并结合 Qlib 回测计算 IC。支持 OpenAI 兼容 API 与本地 Hugging Face/ModelScope 权重两种后端，题目与提示词为中文。提供 CLI、断点续跑、费用估算与离线单元测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三难度层 250 题：公式匹配、结构化改写、开放式挖矿
- Hard 层采用 LLM judge 与 Qlib 回测（full/incremental/standalone IC）双评分
- 支持 OpenAI 兼容 API 与本地 vLLM/transformers 后端，含并发与断点续跑
- 附三个基于 Qwen3.8-27B 微调的 FactorLLM 1.0 检查点权重

## 适用场景

- 评测不同 LLM 在量化因子公式生成上的准确率
- 对比各模型开放式因子挖矿结果的回测盈利性
- 搭建本地推理环境批量跑基准并统计 API 成本

## 场景标签

`模型评测` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L12: Evaluation suite for LLM-based quantitative factor mining, released with the
> L21: |**Hard**|50|Open-ended factor mining: 22 questions derived from research reports, 28 combining factors from public
> L23: Both **OpenAI-compatible APIs** and **local Hugging Face / ModelScope weights**

## 星数曲线

```mermaid
xychart-beta
    title "alphaend-labs/factorllm-benchmark 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `5561853b499f` · [字段定义](../../DATASET.md)*
