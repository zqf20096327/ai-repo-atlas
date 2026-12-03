# keenableai/needle

⭐ 50 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/keenableai/needle) · [官网](https://keenableai.github.io/needle/) · 组织维护

**面向搜索与检索引擎的实时评测基准 CLI（新闻/金融/学术/法律）**

Keenable.ai 发布的搜索与检索基准工具集，包含 news、finance、scholar、legal、agentic_rare 五个基准模块，每个模块提供 generate 与 run 两个子命令：前者从 RSS、Google Trends、SEC 文件、arXiv、Europe PMC、CourtListener 等公共来源按需生成查询与 gold 数据，后者对多个搜索引擎的返回结果评分（nDCG@5、recall@K、MRR@K），评分由确定性匹配器与可选 LLM 相关性裁判组成。安装依赖 uv，LLM 与各引擎需配置对应 API key；仓库本身不提交任何 gold 数据。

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

- 五个基准模块统一 generate/run 双子命令接口，输出 JSONL 查询与 JSON 评测报告
- gold 数据按需从 RSS、Google Trends、SEC XBRL、arXiv、Europe PMC、CourtListener 等公共来源生成，仓库不提交 gold
- 评分结合确定性匹配器（精确/容差匹配）与 LLM 相关性裁判（Google Needs Met 0–4）
- 支持 20 余个搜索引擎作为被测引擎，按厂商限速节流并带 429 退避重试

## 适用场景

- 横向评测多个网页搜索 API 在时事新闻查询上的排序质量
- 评估检索系统对 SEC 财报事实与论文全文细节的召回能力
- 测量各引擎在法律判例与法规检索中的延迟与命中表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Search and retrieval benchmarks from Keenable.ai. A
> L7: benchmark is a query set plus a scoring method. Each one is a module under
> L11: needle <benchmark> generate ... --out queries.jsonl   # produce query rows (JSONL)
> L12: needle <benchmark> run --queries queries.jsonl ...    # evaluate engines on them (JSON report)

## 星数曲线

```mermaid
xychart-beta
    title "keenableai/needle 星数(近 12 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-03"]
    y-axis "stars" 38 --> 51
    line [40, 39, 40, 41, 43, 46, 48, 49, 50, 49, 50, 50]
```

2026-10-31 40 → 2026-12-03 50（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3fcf1f9bcd55` · [字段定义](../../DATASET.md)*
