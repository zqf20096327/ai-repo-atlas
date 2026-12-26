# omarbounawarapy/CrawlViz

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/omarbounawarapy/CrawlViz) · 个人维护

**研究型主题爬虫：链接评分+实时可视化+全程可回放**

面向研究场景的主题聚焦爬虫：在抓取前对候选链接打分，仅展开相关链接；采用两级评分级联——本地 embedding 模型全量打分，中间置信带按预算选择性调用 LLM（OpenRouter/OpenAI/Anthropic/Gemini/NVIDIA/Groq 可选）。核心机制包括 asyncio 事件总线（57 类事件）驱动约十二个独立管线、事件溯源式前端时间线回放、Pydantic 校验的 JSON blueprint 声明式配置。限制：单进程单机应用，SQLite 本地持久化，无端到端/真实 LLM 集成测试。源码安装，Python 3.12+，前端为 React+Vite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两级评分级联：本地 embedding 全量打分，LLM 按预算处理中间带链接
- 事件溯源式实时图可视化与时间线回放（节点级推理详情）
- JSON blueprint 声明式定义爬取起点、相关性判定与停止条件
- CRAWLVIZ_OFFLINE=1 提供无需 key 与网络的离线演示模式

## 适用场景

- 按主题抓取站内相关页面而不被密集外链带偏
- 回放并检查每次抓取/跳过决策的评分依据
- 调低 LLM 调用预算下观察限流退避与预算耗尽行为

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L18: A structural crawl (breadth-first from a seed page) has no notion of *meaning*. Starting from "Black Hole" on Wikip
> L130: |Relevance / expansion|LLM via OpenRouter, OpenAI, Anthropic, Gemini, NVIDIA, or Groq (`aiohttp`-based client)|Sel

## 星数曲线

```mermaid
xychart-beta
    title "omarbounawarapy/CrawlViz 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 15
    line [11, 12, 14, 14]
```

2026-12-05 11 → 2026-12-26 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `1036074f1481` · [字段定义](../../DATASET.md)*
