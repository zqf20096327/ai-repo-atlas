# alp82/goodwatch-monorepo

⭐ 52 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/alp82/goodwatch-monorepo) · [官网](https://goodwatch.app/) · 个人维护

**给影视爱好者：聚合多源评分与流媒体播出的个性化找片网站**

GoodWatch 是一个影视发现与追踪的 Web 应用：将 IMDb、Rotten Tomatoes、Metacritic、TMDB 四个来源合成为单一评分，覆盖 139 国 325 个流媒体服务的播出查询；用户评分生成口味指纹（74 个属性分析）并驱动个性化匹配，支持按心情搜索、剧集分季评分网格、愿望单追踪与流媒体上架提醒。另提供 Discord 机器人（/watch、/together）和接入 ChatGPT/Claude 等 AI 应用的配置。仓库含 Web 应用、搜索服务（含 /mcp）、数据管道与运维配置多个子目录；README 标注安装指南已过时，贡献需先在 Discord 询问。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四源评分聚合：IMDb、烂番茄、Metacritic、TMDB 合为一个分数
- 139 国 325 个流媒体服务的播出归属查询
- 基于 74 属性的口味指纹与个性化匹配度
- 提供 /mcp 端点与 Claude/ChatGPT 接入方式

## 适用场景

- 不知道今晚看什么时，按心情搜索并获得匹配推荐
- 查一部片在我的流媒体订阅里能否观看
- 用评分网格判断剧集哪几季值得追

## 场景标签

 · 领域:消费级应用/影视娱乐

## 证据(README 行号)

> L55: AI apps
> L186: |`goodwatch-search/`|Search roles that serve search and `/mcp`|
> L189: |`goodwatch-qdrant/`|Qdrant vector database for similar titles|

## 星数曲线

```mermaid
xychart-beta
    title "alp82/goodwatch-monorepo 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-24", "2026-12-26"]
    y-axis "stars" 49 --> 53
    line [50, 51, 52, 52]
```

2026-11-27 50 → 2026-12-26 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3eea7c2ba6de` · [字段定义](../../DATASET.md)*
