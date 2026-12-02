# oxylabs/agent-skills

⭐ 866 · JavaScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/oxylabs/agent-skills) · 组织维护

**让 AI agent 调用 Oxylabs 代理与抓取服务的官方技能集**

Oxylabs 官方发布的 agent 技能仓库，包含 5 个技能目录：Proxies、Web Unblocker、Web Scraper API、Agent Browser、Video Data。每个技能为 AI agent 提供结构化指令，用于调用对应的 Oxylabs 服务（代理认证与轮换、受保护页面抓取、结构化 JSON 解析、CDP 远程浏览器、视频数据提取）。提供 Claude Code 插件市场安装与通用 npx 安装两种方式，全部技能通过 .env 环境变量认证，需 Oxylabs 账号凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个技能目录对应 5 类 Oxylabs 服务
- 支持 Claude Code 插件市场一键安装与 npx 通用安装
- 按任务类型提供产品路由表（HTTP 客户端/受保护页面/结构化数据/浏览器操作/视频数据）
- 统一通过 .env 环境变量配置认证凭据

## 适用场景

- 让 AI agent 通过代理抓取受保护网页
- 让 agent 获取电商平台、搜索结果等结构化 JSON 数据
- 通过 Playwright/Puppeteer 自动化操作远程浏览器
- 提取 YouTube 元数据、字幕与视频下载

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Official agent skills for Oxylabs products. Each skill provides structured instructions that AI agents can use to i
> L34: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "oxylabs/agent-skills 星数(近 13 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-10", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02"]
    y-axis "stars" 865 --> 879
    line [877, 878, 876, 877, 878, 873, 870, 869, 868, 869, 868, 866, 866]
```

2026-10-30 877 → 2026-12-02 866（-11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `68b2d76e3fb7` · [字段定义](../../DATASET.md)*
