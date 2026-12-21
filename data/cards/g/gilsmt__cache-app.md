# gilsmt/cache-app

⭐ 29 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/gilsmt/cache-app) · [官网](https://www.cachd.app) · 个人维护

**为重度收藏者整合多平台书签并提供 AI 检索与自动化的个人平台**

跨浏览器、Instagram、TikTok、YouTube、X、GitHub、Pinterest 等平台汇聚书签的统一收藏库，支持智能集合排序、集合摘要、AI agent 全库搜索、自定义自动化（每日摘要、周提醒）、笔记、集合分享链接与浏览器扩展采集。技术栈为 Next.js/Bun/PostgreSQL/Prisma。提供 cachd.app 云托管与 Vercel 自托管两条路径，自托管默认无遥测；订阅计费需自行配置 Stripe，登录依赖 Google OAuth。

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

- 多平台书签聚合，无保存数量上限
- Smart Collections 用 AI 按相关性排序并适应用户偏好
- AI agent 跨全部已存内容搜索，支持自定义自动化
- 暴露 MCP server，供外部 AI agent 读写收藏库

## 适用场景

- 把分散在各平台保存的内容集中管理并重新发现
- 让 AI agent 帮我在收藏库中查找内容
- 配置每日摘要或每周提醒等自动化流程

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L23: - Integrate Cache into your day-to-day by bringing bookmarks from browsers, Instagram, TikTok, YouTube, X, GitHub, 
> L24: - Smart Collections uses AI to rank saved items by relevance and adapt to your preferences over time.
> L27: - Simply ask the Cache AI agent and search across all your saved content.

## 星数曲线

```mermaid
xychart-beta
    title "gilsmt/cache-app 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-22 29 → 2026-12-21 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4d13702efa09` · [字段定义](../../DATASET.md)*
