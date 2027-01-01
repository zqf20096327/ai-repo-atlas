# rmr2024/finextract

⭐ 23 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/rmr2024/finextract) · 个人维护

**SEC 10-K 财务数据抽取的 LLM 幻觉基准与校验流水线**

面向金融文本抽取场景的基准与流水线：用 LLM 从 SEC 10-K 文件中提取财务数字，并通过确定性、离线的 snap-to-source 校验把模型答案对回原文行，修正抄写类错误。提供 BM25/嵌入/混合三路检索的评测、错误分类打分、FastAPI 服务与结果仪表盘，含离线测试套件与合成文件演示。README 明确这是对方法的基准而非产品，样本量小，仅深度测试了一个模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性、离线、无额外 LLM 调用的引用溯源校验，将 held-out 准确率从 75.0% 提至 84.1%
- BM25/嵌入/混合（RRF）三种检索器的召回与延迟评测
- 每条答案输出错误类别（correct/near_miss/scale_error 等）
- FastAPI 服务与仪表盘展示每个字段值、标签及来源行

## 适用场景

- 评测 LLM 从 SEC 文件抽取财务数字的幻觉率
- 对比不同检索器在表格数据召回上的表现
- 本地部署 API 复现抽取与校验流程

## 场景标签

`模型评测` `RAG` `金融量化` · 领域:评测与运维

## 证据(README 行号)

> L5: A benchmark and pipeline for extracting financial figures from SEC 10-K filings with LLMs, and for
> L116: 3. **Ground and verify.** The evaluator checks the quote against the filing. `verify` fuzzy-matches
> L125: - **This benchmarks a method, not a product.** XBRL already tags these 10 fields, which is exactly

## 星数曲线

```mermaid
xychart-beta
    title "rmr2024/finextract 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 25
    line [24, 23, 23]
```

2026-12-03 24 → 2027-01-01 23（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `dc85dd71adcf` · [字段定义](../../DATASET.md)*
