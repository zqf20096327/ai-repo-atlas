# frontsteplabs/CiteLens

⭐ 23 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/frontsteplabs/CiteLens) · [官网](https://frontsteplabs.github.io/CiteLens/) · 组织维护

**帮助研究者找出一篇论文最值得读的施引文献**

CiteLens 是一个文献引文分析工具：输入 arXiv ID/DOI/Semantic Scholar URL 或论文标题，返回按 Impact(45%)、Network(25%)、Relevance(20%)、Context(10%) 四个信号加权排序的施引文献列表，并为每条结果给出英文解释。数据来自 Semantic Scholar、OpenAlex 与 arXiv 的免费 API，无 API key 即可在 demo 模式运行。前端 React，后端 FastAPI，可一键导出 BibTeX/CSV，含时间线与力导向引文网络图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四维加权评分（Impact/Network/Relevance/Context）且每条结果给出排名解释
- 支持 arXiv/DOI/标题/URL 等多种输入格式，提供 REST API（/api/analyze-paper）
- BibTeX/CSV 一键导出、年份/相关性/综述筛选、引文时间线与网络图
- 基于 Semantic Scholar、OpenAlex、arXiv 三个免费开放 API，无需付费订阅

## 适用场景

- 读一篇高被引论文前，快速找出最值得先读的施引文献
- 写文献综述时按影响力与相关性筛选引用
- 分析某论文逐年引用趋势与引文网络结构

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L22: CiteLens gives every citing paper a **multi-signal score** and tells you *why* it ranked there.
> L40: |**Relevance**|20%|Semantic similarity to the seed paper (title + abstract)|
> L86: |Semantic Scholar|Primary paper lookup + citation graph|

## 星数曲线

```mermaid
xychart-beta
    title "frontsteplabs/CiteLens 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 21 --> 24
    line [22, 23]
```

2026-12-10 22 → 2026-12-12 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e1cf7d96b828` · [字段定义](../../DATASET.md)*
