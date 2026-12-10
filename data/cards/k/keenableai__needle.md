# keenableai/needle

⭐ 51 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/keenableai/needle) · [官网](https://keenableai.github.io/needle/) · 组织维护

**面向开发者的网络搜索与检索引擎基准评测 CLI**

来自 Keenable.ai 的实时搜索检索基准工具，以 Python CLI 形式提供，含 news、finance、scholar、legal、agentic_rare 五个基准模块，统一提供 generate（生成查询集）与 run（评测引擎并输出 JSON 报告）两个子命令。金标答案按需从 RSS、Google Trends、Wikidata、SEC 等公开来源实时生成，仓库不提交任何金标；评分混合确定性匹配（nDCG、recall/MRR、答案召回）与 LLM 相关性裁判。通过 OpenRouter 调用 LLM，支持约二十余家搜索引擎逐一配置 API key 接入评测。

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

- 五个基准模块统一 generate/run 子命令接口，输出 JSON 报告
- 金标按需从公开来源生成，仓库不提交金标数据
- 确定性评分为主，news/agentic_rare 用 LLM 裁判打 nDCG@5
- 统一 snippet 长度上限与单并发请求，保证引擎间延迟可比

## 适用场景

- 对比多个搜索 API 在时效性新闻查询上的排序质量
- 评测检索引擎对 SEC 财报事实型查询的答案召回
- 测试引擎对全文级论文检索与语义检索的能力差异

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Search and retrieval benchmarks from Keenable.ai. A
> L11: needle <benchmark> generate ... --out queries.jsonl   # produce query rows (JSONL)
> L12: needle <benchmark> run --queries queries.jsonl ...    # evaluate engines on them (JSON report)

## 星数曲线

```mermaid
xychart-beta
    title "keenableai/needle 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-09", "2026-12-10"]
    y-axis "stars" 40 --> 52
    line [41, 43, 46, 48, 49, 50, 49, 50, 51, 51]
```

2026-11-11 41 → 2026-12-10 51（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bc0b089c0879` · [字段定义](../../DATASET.md)*
