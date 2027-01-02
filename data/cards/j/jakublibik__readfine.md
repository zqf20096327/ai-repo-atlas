# jakublibik/readfine

⭐ 26 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/jakublibik/readfine) · [官网](https://readfine.app) · 个人维护

**自托管 RSS 阅读器，含过滤、相关度评分与可选 AI 摘要**

受 Tiny Tiny RSS 启发的自托管 Web RSS 阅读器，基于 Python/FastAPI/HTMX/PostgreSQL，Docker 部署。功能覆盖 RSS/Atom 与网页抓取订阅、正文可读性提取、条件过滤器、Stories 事件聚合、基于词表的相关度评分（无需 AI key）、多面板自适应布局与 PWA。AI 功能自带密钥：文章摘要、对话、模型评分与定时简报，支持 Anthropic/OpenAI/Gemini 或 OpenAI 兼容端点；另有 MCP 服务器供 AI 助手检索文章。README 声明代码主要由 AI 编写并建议安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- RSS/Atom + CSS 选择器网页抓取订阅，OPML 导入导出
- 基于词表的相关度评分，无需 AI key
- 可选 AI 摘要、文章对话与定时简报（自带密钥）
- 内置 MCP 服务器，可接入 Claude Code/Cursor 检索文章

## 适用场景

- 自托管替代 Tiny Tiny RSS 管理订阅源
- 给无 RSS 的网站配置网页抓取订阅
- 用 AI 摘要和简报快速掌握信息流
- 多用户私有/邀请制实例部署

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L9: A self-hosted web RSS reader (inspired by Tiny Tiny RSS) with web scraping, filters,
> L34: - **AI (bring-your-own-key):** summaries, model-based relevance scoring, chat over articles, and "Catch me up" dige

## 星数曲线

```mermaid
xychart-beta
    title "jakublibik/readfine 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-26", "2027-01-02"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-12-04 24 → 2027-01-02 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8de8b5344d38` · [字段定义](../../DATASET.md)*
