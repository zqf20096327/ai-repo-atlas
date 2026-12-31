# aimeos/pagible

⭐ 615 · PHP · MIT · 推送 2026-12-29 · [GitHub](https://github.com/aimeos/pagible) · [官网](https://pagible.com) · 组织维护

**Laravel 应用内安装的 AI 驱动 CMS 包：写、译、发布内容与生成图片**

可装入任意 Laravel 应用的 API-first 内容管理系统：结构化内容、页面树与版本历史、多语言、多域名与多租户；AI 用于撰写/润色/翻译/发布内容与生成编辑图片，通过 PHP Prisma 接入 LLM 提供商，各 AI 功能需单独配置 API key。后端 PHP 8.2+ 与 Laravel 11-13，管理面板为 Vue.js 3，前端走 JSON:API、管理端走 GraphQL，另提供 40+ MCP 工具供 AI agent 操作内容。以 composer 包分发，MIT 许可。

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

- AI 生成/润色草稿与图片，AI Chat 可创建、翻译并发布页面
- JSON:API（前端只读）+ GraphQL（管理端）+ 40+ MCP 工具
- 多域名、多租户与版本化内容（草稿/发布/回滚）
- 从 WordPress、TYPO3、Statamic、Drupal、Joomla 导入

## 适用场景

- 在已有 Laravel 应用中添加 CMS 与多语言内容管理
- 用 AI agent 通过 MCP 工具自动创建和翻译页面
- 一套应用承载多客户多域名的多租户站点

## 场景标签

`AI 写作` `图像生成` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L9: PagibleAI CMS is an API-first content management system you can install into any Laravel
> L11: and uses AI to write, translate and publish content and to create and edit images.
> L25: * **APIs** - Fast JSON:API for the frontend, GraphQL for the admin and 40+ MCP tools for AI agents

## 星数曲线

```mermaid
xychart-beta
    title "aimeos/pagible 星数(近 12 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-31"]
    y-axis "stars" 608 --> 618
    line [609, 611, 612, 613, 614, 615, 616, 615, 617, 616, 615, 615]
```

2026-12-02 609 → 2026-12-31 615（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1cf12828cbb7` · [字段定义](../../DATASET.md)*
