# keenableai/needle

⭐ 55 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/keenableai/needle) · [官网](https://keenableai.github.io/needle/) · 组织维护

**面向开发者评估搜索引擎的检索基准套件**

Keenable.ai 提供的检索评测基准集合：每个基准是查询集加评分方法，含 news、finance、scholar、legal、agentic_rare 五个模块，统一提供 generate（生成 JSONL 查询）与 run（输出 JSON 评测报告）两个子命令。gold 标注按需从公开来源（RSS、Google Trends、Wikidata、SEC、arXiv、Europe PMC）生成，仓库不提交任何 gold。评分支持 LLM 相关性判官（nDCG@5）与确定性匹配（recall@K、MRR@K、answer-recall），并统一各引擎的 snippet 长度与并发节流。安装依赖 uv。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个基准模块：news、finance、scholar、legal、agentic_rare，统一 generate/run 接口
- gold 按需从 RSS、Google Trends、Wikidata、SEC XBRL、arXiv/EuropePMC 公开来源生成
- 评分结合 LLM 判官（nDCG@5）与确定性匹配器（recall@K、MRR@K）
- 统一 snippet 证据上限、单引擎在飞请求与限速重试，保证跨引擎延迟可比

## 适用场景

- 评测多个 web 搜索 API 在时效性新闻查询上的排序质量
- 衡量搜索引擎对 SEC 财报事实与法规条文的检索能力
- 对比论文检索中标题、全文线索与语义检索各环节的差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Search and retrieval benchmarks from Keenable.ai. A
> L11: needle <benchmark> generate ... --out queries.jsonl   # produce query rows (JSONL)
> L12: needle <benchmark> run --queries queries.jsonl ...    # evaluate engines on them (JSON report)

## 星数曲线

```mermaid
xychart-beta
    title "keenableai/needle 星数(近 8 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-27"]
    y-axis "stars" 48 --> 56
    line [50, 49, 50, 51, 52, 53, 54, 55]
```

2026-11-28 50 → 2026-12-27 55（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `14f2bc88b8b8` · [字段定义](../../DATASET.md)*
