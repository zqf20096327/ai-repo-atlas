# iAmGiG/gex-llm-patterns

⭐ 38 · Python · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/iAmGiG/gex-llm-patterns) · 个人维护

**用混淆测试验证 LLM 能否从期权数据推断市场结构的博士研究仓库**

博士研究项目，检验 LLM 能否通过数值结构本身（而非训练记忆）识别期权做市商 gamma 敞口（GEX）约束。核心方法是时间混淆测试：剥离日期、代码与上下文标记，迫使模型仅凭数值推理。含两篇已发表论文（IEEE BigData 2025、AIAI 2026）与一篇 MDPI JRFM 论文，并公开一处数据缺陷的更正说明。基础设施含 8180 万份合约的 PostgreSQL 数据库、Alpha Vantage 数据采集与 OpenAI Batch API 评估流水线。声明仅供学术研究，非交易建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 时间混淆测试：剥离日期与代码，仅保留数值结构
- WHO→WHOM→WHAT 因果框架约束每次检测的输出
- PostgreSQL 数据库存储 81.8M 期权合约（2020–2025）
- 论文 LaTeX 源码与评估脚本随仓库公开

## 适用场景

- 复现 LLM 结构推理的混淆测试实验
- 搭建期权链历史数据的采集与存储流水线
- 引用已发表的 GEX 检测方法论

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L16: PhD research investigating whether Large Language Models can detect structural constraints in financial markets thr
> L55: ### IEEE BigData 2025 ✅ Published — Single-Day Obfuscation Testing
> L69: - **DOI**: 10.1007/978-3-032-30801-6_10

## 星数曲线

```mermaid
xychart-beta
    title "iAmGiG/gex-llm-patterns 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-11-26", "2026-12-04", "2026-12-07"]
    y-axis "stars" 32 --> 39
    line [33, 35, 36, 37, 38, 38]
```

2026-11-07 33 → 2026-12-07 38（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `08306b43c225` · [字段定义](../../DATASET.md)*
