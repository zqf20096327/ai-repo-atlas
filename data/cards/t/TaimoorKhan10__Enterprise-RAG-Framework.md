# TaimoorKhan10/Enterprise-RAG-Framework

⭐ 19 · Python · 推送 2026-12-29 · [GitHub](https://github.com/TaimoorKhan10/Enterprise-RAG-Framework) · [官网](https://runspan.publicmug1.chatgpt.site/rankshift.html) · 个人维护

**RAG 检索变更的回归比对工具：在 CI 中抓取被均值掩盖的查询退化**

读取带评分的 TREC-style run 文件与 BEIR-style 判定，比对两份排序结果（Recall/MRR/nDCG），生成可过滤的 HTML 报告，列出丢失与新增的相关文档 ID；在均值持平的场景下仍能暴露单条查询的最佳结果丢失。支持 JSONL 配对输入、标准输入、--fail-on-regression 的非零退出码供 GitHub Actions 门禁。核心比对仅用 Python 3.10+ 标准库本地运行，无需模型或服务器；README 另列出实验性的完整 RAG 管线组件（BM25、FAISS、生成等），需额外依赖与凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐查询比对两份排序结果，输出丢失/新增的相关文档 ID
- 支持 --fail-on-regression 退出码，可在 GitHub Actions 中做门禁
- 核心比对仅依赖 Python 标准库，本地运行、无需模型或服务器
- 提供 --demo 生成的交互式 HTML 报告示例

## 适用场景

- 更换 embedding 模型、reranker 或分块策略前比对检索质量
- 在 CI 中拦截被平均指标掩盖的单查询检索退化
- 对私有语料用不透明 ID 生成可公开的比对报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Find the queries that got worse after a retrieval change.** Compare two sets of ranked document IDs before switchi
> L17: Open `review.html` and switch between **Regressions** and **Lost evidence**. Gate lost evidence in GitHub Actions o
> L62: **CI behavior** — A valid comparison exits 0 by default. With `--fail-on-regression`, any query with a lower score 

## 星数曲线

```mermaid
xychart-beta
    title "TaimoorKhan10/Enterprise-RAG-Framework 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-12-26 19 → 2027-01-01 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `199d5a0dd4ab` · [字段定义](../../DATASET.md)*
