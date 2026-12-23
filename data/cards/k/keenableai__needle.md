# keenableai/needle

⭐ 54 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/keenableai/needle) · [官网](https://keenableai.github.io/needle/) · 组织维护

**面向开发者的搜索与检索引擎在线基准评测工具集**

Keenable.ai 发布的实时搜索与检索基准 CLI：包含 news、finance、scholar、legal、agentic_rare 五个基准模块，统一提供 generate（生成查询 JSONL）与 run（评测引擎并输出 JSON 报告）两个子命令。gold 数据按需从 RSS、Google Trends、Wikidata、SEC 文件、arXiv、Europe PMC 等公开来源生成，仓库本身不提交任何 gold。评分结合 LLM 相关性判断（nDCG@5）与确定性匹配（recall@K、MRR@K、answer-recall），支持配置延迟计量、限速重试与错误分类。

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

- 五个基准模块统一 generate/run 接口
- gold 按需从公开来源生成，仓库不提交 gold 数据
- LLM 判断与确定性评分两种打分路径
- 支持约 30 个搜索引擎的 API key 配置与限速控制

## 适用场景

- 对多个 web 搜索引擎做统一排序质量对比
- 评测引擎对时效性新闻查询的检索表现
- 测试引擎对学术论文与判例的已知条目检索能力

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Search and retrieval benchmarks from Keenable.ai. A
> L11: needle <benchmark> generate ... --out queries.jsonl   # produce query rows (JSONL)
> L17: |`news`|fresh, time-sensitive queries from live RSS + Google Trends|LLM relevance judge → nDCG@5|

## 星数曲线

```mermaid
xychart-beta
    title "keenableai/needle 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 47 --> 55
    line [48, 49, 50, 49, 50, 51, 52, 53, 54, 54]
```

2026-11-24 48 → 2026-12-23 54（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c202130d4319` · [字段定义](../../DATASET.md)*
