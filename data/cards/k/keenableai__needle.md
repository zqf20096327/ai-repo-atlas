# keenableai/needle

⭐ 50 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/keenableai/needle) · [官网](https://keenableai.github.io/needle/) · 组织维护

**面向开发者评测搜索引擎的检索基准 CLI 工具集**

Keenable.ai 发布的搜索与检索基准工具集，含 news/finance/scholar/legal/agentic_rare 五个基准模块，统一提供 generate（生成查询集）与 run（评测引擎并输出 JSON 报告）两个子命令。gold 数据按需从 RSS、Google Trends、SEC 文件、arXiv、Europe PMC 等公开来源生成，仓库不提交任何 gold。评分采用 LLM 相关性判定 + nDCG@5 或确定性 recall@K/MRR@K，通过 OpenRouter 调用 LLM，支持按 --engines 指定数十种搜索/检索引擎进行对比评测。使用 uv 安装运行。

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

- 五个基准模块（news/finance/scholar/legal/agentic_rare），统一 generate/run 子命令接口
- gold 按需从 RSS、Google Trends、SEC XBRL、arXiv、Europe PMC 等公开来源生成
- 确定性评分为主，finance 可选 LLM backstop，news/scholar/legal 输出 nDCG@5 或 recall@K/MRR@K
- 支持数十种搜索/检索引擎，含 claude-search 与 chatgpt-search 的服务端 web search 通道

## 适用场景

- 评测各搜索 API 对时效性新闻查询的排序质量
- 检验检索引擎对 SEC 财报事实的答案召回率
- 对比学术搜索引擎在全文本检索与语义检索上的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Search and retrieval benchmarks from Keenable.ai. A
> L17: |`news`|fresh, time-sensitive queries from live RSS + Google Trends|LLM relevance judge → nDCG@5|
> L29: Uses uv: `uv sync`, then `uv run needle ...`

## 星数曲线

```mermaid
xychart-beta
    title "keenableai/needle 星数(近 11 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07"]
    y-axis "stars" 38 --> 51
    line [39, 40, 41, 43, 46, 48, 49, 50, 49, 50, 50]
```

2026-11-07 39 → 2026-12-07 50（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9c4b7c9dd552` · [字段定义](../../DATASET.md)*
