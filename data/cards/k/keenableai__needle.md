# keenableai/needle

⭐ 55 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/keenableai/needle) · [官网](https://keenableai.github.io/needle/) · 组织维护

**给搜索/检索引擎做在线评测的基准测试套件**

来自 Keenable.ai 的搜索与检索基准：每个基准是一个查询集加评分方法，覆盖新闻、金融、学术、法律、稀有词五类，通过 `generate` 从公开来源按需生成 gold，`run` 并行评测多个搜索引擎并输出 JSON 报告。评分机制包括 LLM 相关性判卷（nDCG@5）与确定性答案匹配（recall/MRR@K），并统计延迟、账户错误与服务错误。CLI 通过 uv 安装，引擎各需 API key，无 key 的 Keenable 端点受速率限制。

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

- 5 个基准模块（news/finance/scholar/legal/agentic_rare），统一 generate/run 两步接口
- 并行评测多引擎，统一 snippet 预算保证证据文本可比
- 确定性评分（answer-recall@K、MRR@K）加可选 LLM 判卷兜底
- 支持 20+ 搜索引擎，含通过 Claude/ChatGPT 服务端 web 搜索工具的通道

## 适用场景

- 横向对比多个搜索 API 在时效性查询上的排序质量
- 评测检索引擎对金融事实、论文与判例的已知项检索能力
- 按统一评分方法复现搜索评测并生成 JSON 报告

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Search and retrieval benchmarks from Keenable.ai. A
> L7: benchmark is a query set plus a scoring method. Each one is a module under
> L17: |`news`|fresh, time-sensitive queries from live RSS + Google Trends|LLM relevance judge → nDCG@5|

## 星数曲线

```mermaid
xychart-beta
    title "keenableai/needle 星数(近 8 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-09", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-27", "2026-12-28"]
    y-axis "stars" 48 --> 56
    line [49, 50, 51, 52, 53, 54, 55, 55]
```

2026-11-29 49 → 2026-12-28 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `880da7dfee8b` · [字段定义](../../DATASET.md)*
