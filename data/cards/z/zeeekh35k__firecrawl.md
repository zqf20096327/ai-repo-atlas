# zeeekh35k/firecrawl

⭐ 538 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/zeeekh35k/firecrawl) · [官网](https://zeeekh35k.github.io/firecrawl/) · 个人维护

**面向 Agent 的知识基建：把网页转成干净 Markdown**

一个可编程的网页转数据摄取引擎，供工程团队将多页网站转换为训练语料与检索索引。机制包括：递归站点遍历发现嵌套路由（无 sitemap 时亦可）、无头渲染解析客户端单页应用、基于 schema 的抽取器输出净化 Markdown 或带类型的 JSON，供下游向量管线使用。自述可自托管运行在本地机器，MIT 许可，通过 git clone 获取源码并以 Python 模块方式运行 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 递归站点遍历，可在无 sitemap 时发现嵌套路由
- 无头渲染解析客户端渲染的单页应用
- schema 驱动抽取，输出净化 Markdown 或带类型 JSON
- 支持自托管，本地运行

## 适用场景

- 把多页网站转成训练语料或检索索引
- 为向量数据库准备结构化 Markdown 数据
- 抓取客户端渲染（SPA）网站的内容

## 场景标签

`网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Knowledge infrastructure for agents — turn web pages into clean Markdown**
> L18: To convert sprawling multi-page websites into clean training corpora and retrieval indexes, engineering teams deplo

## 星数曲线

```mermaid
xychart-beta
    title "zeeekh35k/firecrawl 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 537 --> 542
    line [541, 538, 538]
```

2026-12-26 541 → 2026-12-31 538（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `230ebca33324` · [字段定义](../../DATASET.md)*
