# lifeidle/llm-quant-benchmarks

⭐ 19 · HTML · 推送 2026-12-22 · [GitHub](https://github.com/lifeidle/llm-quant-benchmarks) · [官网](https://models.specul.com/benchmark/) · 个人维护 · 中文 README

**本地 LLM 用户选 GGUF 量化版本的基准对比数据集**

一份 GGUF 量化质量对比数据仓库，覆盖 Qwen4-35B-A3B、Qwen3.8-27B、Flash-Next、Inkling-2-Mini、Muse Glimmer 1.5、DeepSeek-V4.1-Flash 六个模型与 12 个基准。机制上以「官方分×保真度」估算量化后得分，用保真度（KLD/Top-1/PPL）、能力保留率、Pareto 前沿与 kill-zone 分析辅助选型；所有数字带可溯源账本（22 个来源组、462 个数字），并提供在线交互页面与本地 HTML 工具、双语报告与 19 个 Python 图表生成器。限制：各模型保真度协议不同，只用于方向性判断，不可引用绝对分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 估算机制：官方分×量化层保真度，输出量化后估计分
- 60 个量化层的分层选型矩阵与 size×fidelity 散点图
- 462 个可验证数字的溯源账本与审计修正记录
- 双语报告与 site/ 目录下 19 个可重跑的 Python 生成器

## 适用场景

- 我在 24GB 显存预算内挑选合适的 GGUF 量化层级
- 我想对比两个模型的量化候选谁更值得部署
- 我需要核查某个量化评测数字的原始出处

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L1: # LLM Quant Benchmarks
> L3: **English** · 中文 · Quantized LLM selection: fidelity · capability retention · Pareto frontier · the **kill zone**
> L163: |`site/SOURCES.en.md` / ZH / interactive|**Provenance ledger**: 22 source groups, 462 verifiable numbers, 6 docume

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/llm-quant-benchmarks 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-12-07 17 → 2026-12-24 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `cfedd462c48f` · [字段定义](../../DATASET.md)*
