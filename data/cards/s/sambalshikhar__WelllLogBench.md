# sambalshikhar/WelllLogBench

⭐ 4 · Python · CC-BY-4.0 · 推送 2026-12-22 · [GitHub](https://github.com/sambalshikhar/WelllLogBench) · 组织维护

**评测 LLM 井测井解释能力的基准与领域模型复现工具**

WellLogBench 提供 1,075 条经专家审核的测井解释问题（public60 含参考答案、private40 供排行榜），覆盖孔隙度、渗透率、岩性等 7 类，配 40 口公开井的 LAS 数据。仓库包含数据加载器、评测框架（用 Qwen4-35B-A3B 作裁判打分）与论文模型 WellLogLLM-3.7B 的复现工具，可通过 Petrophys 把自有井的原始 LAS 日志转成结构化上下文后向模型提问并评分。需 Python 3.10+，模型服务依赖 vLLM，参考裁判需多张 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,075 条专家审核问题，分 single-formation/multi-well/cross-formation 三级推理
- Dynamic Feature Selection：模型先选上下文键，最多减少 70% 输入 token
- 开放排行榜，支持提交模型在留出的 private40 上评分
- WellLogLLM-3.7B 开放权重并附 GGUF 版本

## 适用场景

- 评测我的模型在测井解释任务上的表现并提交排行榜
- 复现论文中的 WellLogLLM 评测结果
- 用自有井的 LAS 数据让模型生成解释并对照专家评分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9:  An expert-reviewed benchmark and post-trained models for well-log interpretation.
> L53: WellLogBench tests whether a language model can interpret well logs: the long, multivariate, depth-indexed measurem
> L55: evaluation harness and the WellLogLLM reproduction of the paper

## 星数曲线

```mermaid
xychart-beta
    title "sambalshikhar/WelllLogBench 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8a34cfe1e6fa` · [字段定义](../../DATASET.md)*
