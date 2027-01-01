# NikolaT24/Paper-Trail

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/NikolaT24/Paper-Trail) · [官网](https://nikolatopalov.com/work/paper-trail/#contracts) · 个人维护

**英国公共采购检索基准与双语发票取证演示应用**

作者基于 UK Contracts Finder 的 73,931 条记录构建的检索基准：18,760 条可检索描述、7,665 个留出查询，对比 BM25 与 BM25+梯度提升重排（首条精确率 61.04%→62.44%），并附带不确定结果送审规则。另含一个 TypeScript 发票调查应用：用 6 条合成记录回答英/德语采购问题，按证据时间截断与文档扣留演示结论变化，无证据时返回 insufficient 且不调用模型。运行需 Node.js 24.3+，无 API key；Python 用于离线基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7,665 个留出查询上的 BM25 与重排对比结果及公开 JSON
- 按时间截断与扣留文档的证据规则引擎，输出精确引用集
- 12 个问题、7 个需弃答的发票回归测试（关键词与混合检索均 12/12）
- 混合检索：TF-IDF 权重 28% + 人工概念分 72%

## 适用场景

- 复现英国公共采购检索基准结果
- 演示证据不足时系统应弃答而非给出结论
- 教学或评审中展示引用核对与检索追踪流程

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: I filtered 73,931 UK Contracts Finder records into **18,760 searchable descriptions**. For each held-out title, I c
> L13: |Method|Exact first result on 7,665 titles|Correct record in top five|
> L73: 2. **Rank the passages.** Both methods expand recognized questions with procurement terms. Keyword search scores wo

## 星数曲线

```mermaid
xychart-beta
    title "NikolaT24/Paper-Trail 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `42e28bc72b28` · [字段定义](../../DATASET.md)*
