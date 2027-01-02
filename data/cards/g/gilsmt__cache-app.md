# gilsmt/cache-app

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/gilsmt/cache-app) · [官网](https://www.cachd.app) · 个人维护

**个人收藏夹聚合平台：汇聚各平台保存内容并支持 AI 检索**

将浏览器、Instagram、TikTok、YouTube、X、GitHub、Pinterest 等平台的收藏集中到一处，围绕保存意图组织收藏库。关键机制包括：Smart Collections 用 AI 按相关性排序并适应用户偏好、集合单行摘要、AI agent 跨库搜索、自定义自动化（日报/摘要/提醒）、笔记、公开分享集合视图、浏览器扩展采集。支持云托管（cachd.app）与自托管（Vercel 部署或本地运行），默认零遥测；自托管需配置 Bun、Node.js、PostgreSQL 与 AI provider，订阅计费需另配 Stripe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 聚合多平台收藏，保存数量无上限
- AI agent 跨全部保存内容搜索，Smart Collections 按相关性排序
- MCP server 供 AI agent 直接读写收藏库
- 自定义自动化：每日摘要、总结、每周提醒

## 适用场景

- 把散落在各平台的收藏统一管理并重新发现
- 通过对话搜索自己保存过的内容
- 配置每日摘要或每周提醒的自动化工作流
- 让外部 AI agent 通过 MCP 操作个人收藏库

## 场景标签

`知识库管理` `语义搜索` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: - Smart Collections uses AI to rank saved items by relevance and adapt to your preferences over time.
> L27: - Simply ask the Cache AI agent and search across all your saved content.
> L107: Cache App exposes an MCP server so AI agents can read and write your library directly. Search bookmarks, save new 

## 星数曲线

```mermaid
xychart-beta
    title "gilsmt/cache-app 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-04 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9b645b466a9c` · [字段定义](../../DATASET.md)*
