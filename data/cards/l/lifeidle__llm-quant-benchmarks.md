# lifeidle/llm-quant-benchmarks

⭐ 19 · HTML · 推送 2026-12-22 · [GitHub](https://github.com/lifeidle/llm-quant-benchmarks) · [官网](https://models.specul.com/benchmark/) · 个人维护 · 中文 README

**GGUF 量化质量对比与模型选型的基准数据集**

以基准数据与报告形式组织的量化选型资料集：覆盖 6 个模型、78 个量化档位，用 KLD / Top-1 / PPL 等保真度指标估算量化后得分，提供 Pareto 前沿与 kill-zone 分析、分层选型矩阵与多个交互式浏览器页面。每个数字附来源清单（provenance ledger），报告提供中英双语。该仓库已迁移至 speai/llm-quantization-benchmark，本仓库作为旧版只读存档保留。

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

- 6 模型 / 78 档位的 GGUF 量化保真度与能力保持数据
- 分层选型矩阵与 size × fidelity 散点图交互页面
- 来源清单含 22 个来源组、462 个可核验数字
- 中英双语报告与数据台账文件

## 适用场景

- 在固定显存预算下挑选合适的 GGUF 量化档位
- 查看同一模型 Q4 与 Q5 档位的实测差异
- 交叉核对量化社区各发布方的测试数据来源

## 场景标签

`模型评测` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L10: > This repository remains online as a read-only archive of the earlier 6-model / 78-tier version (old site).
> L35: > Method (shared by all four benchmark repos and their panorama charts): full score = geometric mean of 6 common AA
> L183: |`site/SOURCES.en.md` / ZH / interactive|**Provenance ledger**: 22 source groups, 462 verifiable numbers, 6 docume

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/llm-quant-benchmarks 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-18", "2026-12-23", "2026-12-26"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-12-07 17 → 2026-12-26 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c4a5b2677e19` · [字段定义](../../DATASET.md)*
