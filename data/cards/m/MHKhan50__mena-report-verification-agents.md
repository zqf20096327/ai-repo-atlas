# MHKhan50/mena-report-verification-agents

⭐ 9 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/MHKhan50/mena-report-verification-agents) · 个人维护

**面向分析师与记者的多源报道佐证对比工具**

以 agent 流水线对比多个信源对同一 MENA 事件的报道：ClaimAgent 抽取各信源主张，CompareAgent 用语言无关的字符 n-gram 相似度分组、按独立来源计数并做立场门控，BriefingAgent 输出每条主张的佐证/单源结论与争议方。附两项基于 ANS 阿语新闻立场数据集的真实数据研究及结果表格。MIT 许可，CPU 运行，一分钟内完成；依赖 numpy/pandas/scikit-learn 等科学计算栈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ClaimAgent/CompareAgent/BriefingAgent 三段式佐证计数流水线
- 近似转载文本按 shingle Jaccard 合并为单一独立来源
- 立场门控将误判佐证从 83.5% 降至 28.5%（ANS 测试对）
- 不判定真伪，仅记录报告关系与独立来源数

## 适用场景

- 记者核对某条新闻主张有哪些独立信源支持
- 分析师识别转载稿件之间的非独立性
- 为阿语主张验证研究复现 claim-only 基线

## 场景标签

`多智能体` `科研工具` · 领域:Agent 开发

## 证据(README 行号)

> L16: ## Key findings
> L49: ## Real-data study: does similarity count a contradiction as corroboration?
> L74: ## Real-data study: can a claim be judged without reading its source?

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/mena-report-verification-agents 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 10
    line [6, 8, 9, 9]
```

2026-12-26 6 → 2027-01-02 9（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `d9fc424cb7b8` · [字段定义](../../DATASET.md)*
