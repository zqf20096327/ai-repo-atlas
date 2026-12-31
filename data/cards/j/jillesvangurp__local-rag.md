# jillesvangurp/local-rag

⭐ 3 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jillesvangurp/local-rag) · 个人维护

**本地 RAG 新闻/RSS 阅读器：自控算法的信息流过滤**

面向对信息源有筛选需求的个人用户的新闻阅读器：读取 RSS/Atom 订阅，可从无 feed 的网站提取文章链接，支持 Mastodon、Bluesky、YouTube 频道。用户通过规则（标题/URL/正则匹配、阅读优先级）与 1-5 评分控制排序，可选本地 LLM（经 Ollama）实现相关故事聚合、摘要、翻译、分类打标与 Ask AI，并经 MCP 接入外部助手。不装模型时阅读、关键词搜索、规则等功能仍可用。提供打包 ZIP 与源码两种运行方式，浏览器访问，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSS/Atom 订阅与无 feed 网站的链接提取
- 可组合的过滤规则系统（字面/RE2 正则匹配、四级阅读优先级）
- Ollama 本地模型：聊天工具调用、摘要翻译、分类打标与嵌入排序
- 分类规则学习：shadow 规则需 50 次校验与 98% 一致率才能自动激活

## 适用场景

- 自选信息源并控制排序算法的个人新闻阅读
- 用本地模型对订阅内容做摘要与分类，不经云端
- 通过 MCP 让外部助手查询本地图库

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Local Rag is a personal news reader for people who are opinionated about who and what they follow and want control o
> L29: You can read feeds, import your subscriptions, set up rules, take notes and search by keyword without installing AI
> L31: Optional local models help group related stories, separate reporting from opinion, summarize and translate articles

## 星数曲线

```mermaid
xychart-beta
    title "jillesvangurp/local-rag 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `85e62c41c5c6` · [字段定义](../../DATASET.md)*
