# GrahamPrecious2002/openai-evals

⭐ 436 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/GrahamPrecious2002/openai-evals) · [官网](https://grahamprecious2002.github.io/openai-evals/) · 个人维护

**Windows 10/11 上的 LLM 评测框架 OpenAI Evals 参考页面**

面向 Windows 10/11 用户的 OpenAI Evals 参考页面：介绍如何用 `oaieval` 运行注册表评测、编辑 YAML 定义自定义评测、用 `oaievalset` 批量基准测试并导出 JSONL 结果。以问答体呈现一位机器学习工程师的日常工作流：回归测试抽取 prompt、对比模型版本、用 exact-match 与 includes grader 出报告。声明为独立撰写页面，与 OpenAI 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 `oaieval` 运行单条评测与 `oaievalset` 批量基准测试的工作流
- 基于 eval registry 复制并编辑 YAML 定义自定义评测
- 输出逐样本 JSONL 结果供人工检查边缘案例
- 附带 exact-match 与 includes 等 grader 的使用说明

## 适用场景

- 上线前对抽取类 prompt 做回归测试
- 对比不同模型版本在相同评测上的表现
- 将逐样本评测结果导出并写入团队报告

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L5:  Openai Evals, LLM testing, prompt evaluation, model benchmarking, eval registry
> L25: Most mornings start with `oaieval` pointed at a fresh prompt variant and a registry eval like `fact.yaml`. I scan t
> L59: Openai Evals is an open-source project maintained by OpenAI. OpenAI and related names are trademarks of their respe

## 星数曲线

```mermaid
xychart-beta
    title "GrahamPrecious2002/openai-evals 星数(近 6 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 13 --> 474
    line [51, 184, 256, 369, 436, 436]
```

2026-12-24 51 → 2026-12-29 436（+385）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5f579ad2afba` · [字段定义](../../DATASET.md)*
