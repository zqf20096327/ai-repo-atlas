# palakjain04/Cosmos-code

⭐ 6 · TypeScript · 推送 2026-12-19 · [GitHub](https://github.com/palakjain04/Cosmos-code) · [官网](https://pjcosmos.vercel.app) · 个人维护

**面向太空科学研究者的语义检索与引用问答平台**

基于 10,000+ OpenAlex 论文的太空科研智能平台：混合语义检索（稠密嵌入+TF-IDF，透明重排打分）、交互式知识图谱（主题/任务/国家/机构关联）、带统计检验的新兴趋势信号、跨主题研究机会发现，以及只允许引用检索来源的 RAG 问答助手。默认答案生成器为抽取式（无 LLM），可选接入 Anthropic Claude。React 前端 + FastAPI 后端，附 22 课学习指南与 Vercel 部署教程，提供在线 demo。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：稠密嵌入+TF-IDF 联合召回，四分量透明重排打分逐项返回 UI
- RAG 助手只准引用编号来源，含证据门限与无效引用核验降级机制
- 知识图谱限制节点数与展开策略以避免'毛球图'，支持 ?focus= 深链
- 趋势信号采用 Poisson 近似 z 检验与相对语料增长率判定新兴/衰退

## 适用场景

- 按含义而非关键词查找太空科学论文并查看匹配原因
- 在研究地图上探索主题、任务与国家间的关联
- 提出问题并获得带 [n] 引用的溯源回答
- 发现语义相近但联合研究不足的主题组合

## 场景标签

`知识图谱` `RAG` `语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L13: Space research is spread across thousands of papers, missions and institutions. COSMOS makes it something you can e
> L24: |**Research Assistant**|Grounded Q&A that may only use retrieved sources, cites them as `[n]`, and says so when evi
> L136: `POST /ask {question, paper_id?, top_k?}` runs `backend/app/rag/`:

## 星数曲线

```mermaid
xychart-beta
    title "palakjain04/Cosmos-code 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-16 5 → 2026-12-20 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `eea9c8d69413` · [字段定义](../../DATASET.md)*
