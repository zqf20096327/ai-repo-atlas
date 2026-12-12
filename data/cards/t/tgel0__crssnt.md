# tgel0/crssnt

⭐ 97 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/tgel0/crssnt) · [官网](https://crssnt.com) · 个人维护

**把 RSS/Atom 订阅源转为 LLM 友好 Markdown/JSON 的 API 服务**

crssnt 提供托管 API，将 RSS/Atom 订阅源转换为面向语言模型的 Markdown 或 JSON 输出，并支持从公开 Google Sheet 生成订阅源。关键机制包括：llm_compact 参数生成紧凑输出、最多并行抓取 10 个源并按日期合并排序、timestamp 截断与 max_items 限量的增量过滤、多源失败的部分容错。服务以瞬态处理器方式运行、不存储订阅源数据；也可作为 Firebase Cloud Functions（Node.js 22）自托管，官方推荐多数用户使用托管服务。原 /preview 端点已弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSS/Atom 转 LLM 优化的 Markdown/JSON，llm_compact 参数控制紧凑度
- 最多并行聚合 10 个订阅源，合并后按日期自动排序，容错部分源失败
- timestamp 截断与 max_items（/v1/feed/* 每源上限 25，/v1/sheet/* 上限 50）增量过滤
- 支持从公开 Google Sheet 生成 RSS/Atom/JSON/Markdown

## 适用场景

- 把新闻订阅源内容接入 LLM 工作流
- 从多个订阅源聚合最近条目供模型读取
- 把 Google Sheet 数据发布为订阅源或转为模型友好格式

## 场景标签

`RAG` `网页抓取` `文档解析` · 领域:效率与自动化

## 证据(README 行号)

> L14: `crssnt` converts RSS/Atom feeds into LLM-friendly Markdown or JSON. This simplifies integrating feed content into 
> L31: * **LLM-Optimized Conversion:** Transforms RSS/Atom feeds into structured Markdown or JSON, with an `llm_compact` o
> L70: `crssnt` can be self-hosted as Firebase Cloud Functions (Node.js 22). Refer to the Firebase documentation for deplo

## 星数曲线

```mermaid
xychart-beta
    title "tgel0/crssnt 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 96 --> 98
    line [97, 97]
```

2026-11-13 97 → 2026-12-12 97（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a65852ea8265` · [字段定义](../../DATASET.md)*
