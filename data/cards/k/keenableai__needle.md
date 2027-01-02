# keenableai/needle

⭐ 58 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/keenableai/needle) · [官网](https://keenableai.github.io/needle/) · 组织维护

**面向开发者的实时搜索与检索引擎评测基准 CLI**

由 Keenable.ai 提供的搜索/检索评测基准，每个基准是查询集加评分方法，含 news、finance、scholar、legal、agentic_rare 五个模块，统一通过 generate 生成查询、run 评测引擎并输出 JSON 报告。gold 标准按需从公开来源（RSS、Google Trends、Wikidata、SEC、arXiv 等）生成，仓库不提交标注数据。评测对象为 Exa、Tavily、Brave 等 20 余个搜索 API 引擎，统一截断证据文本与并发以保证延迟可比；news/agentic_rare 用 LLM 相关性裁判计 nDCG@5，finance/scholar/legal 用确定性匹配计 recall/MRR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个基准模块：news/finance/scholar/legal/agentic_rare，统一 generate+run CLI 接口
- gold 按需从公开来源生成，仓库不提交任何标注数据
- 统一 --snippet-chars 截断与单请求并发控制，使跨引擎延迟与证据可比
- 确定性匹配为主、LLM 裁判为辅（finance 的 judge 只可升级不可撤销命中）

## 适用场景

- 对比多个搜索 API 引擎在时事类查询上的排序质量
- 评测引擎对 SEC 财报、判例、论文等已知项的检索能力
- 以固定查询样本做可复现的延迟与错误率对比

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Search and retrieval benchmarks from Keenable.ai. A
> L12: needle <benchmark> run --queries queries.jsonl ...    # evaluate engines on them (JSON report)
> L56: Every bench queries all engines in parallel, and each engine has one request in

## 星数曲线

```mermaid
xychart-beta
    title "keenableai/needle 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-27", "2026-12-30", "2027-01-02"]
    y-axis "stars" 49 --> 59
    line [50, 51, 52, 53, 54, 55, 58, 58]
```

2026-12-04 50 → 2027-01-02 58（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0057d65bb99a` · [字段定义](../../DATASET.md)*
