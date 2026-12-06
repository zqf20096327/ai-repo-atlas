# aimeos/pagible

⭐ 611 · PHP · MIT · 推送 2026-12-05 · [GitHub](https://github.com/aimeos/pagible) · [官网](https://pagible.com) · 组织维护

**面向 Laravel 应用的 AI 驱动 API-first CMS 软件包**

可安装进任意 Laravel 应用的 API-first 内容管理系统：结构化内容、页面树、版本管理、多语言、多域名与多租户，前端走 JSON:API、管理端走 GraphQL，另提供 40+ MCP 工具供 AI agent 管理内容。AI 部分通过 PHP Prisma 接入各 LLM 提供商，用于生成/翻译/发布内容与图像编辑，各 AI 功能需单独配置 API key，无共享回退。要求 PHP 8.2+、GD 扩展及 SQLite/MySQL/PostgreSQL/SQL Server 之一，需运行 Laravel 调度器与队列 worker。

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

- 40+ MCP 工具供 Claude/ChatGPT/Cursor 等 agent 搜索、创建、编辑、翻译、发布内容
- AI 经 PHP Prisma 接入任意支持的提供商，覆盖内容生成、图像、转录与翻译
- JSON:API 只读前端 API + GraphQL 管理 API + Laravel Scout 全文检索
- 多域名/多租户、版本历史、付费页面访问（Stripe/Paddle/Mollie）

## 适用场景

- 在现有 Laravel 应用中加入带 AI 写作与翻译的 CMS
- 一套应用托管多客户多域名的多租户站点
- 让 AI agent 通过 MCP 工具代为管理页面内容
- 从 WordPress/TYPO3/Drupal 等平台迁移内容

## 场景标签

`AI 写作` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: PagibleAI CMS is an API-first content management system you can install into any Laravel
> L19: * **AI-Powered** - AI generates and enhances drafts and images
> L25: * **APIs** - Fast JSON:API for the frontend, GraphQL for the admin and 40+ MCP tools for AI agents

## 星数曲线

```mermaid
xychart-beta
    title "aimeos/pagible 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 598 --> 612
    line [601, 599, 602, 603, 604, 605, 604, 608, 609, 611, 611]
```

2026-11-02 601 → 2026-12-06 611（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `3b1f6c4a5292` · [字段定义](../../DATASET.md)*
