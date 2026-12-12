# oxylabs/agent-skills

⭐ 865 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/oxylabs/agent-skills) · 组织维护

**Oxylabs 产品官方 AI agent 技能集：教 agent 正确接入其代理与抓取服务**

Oxylabs 官方发布的 agent 技能仓库，收录 5 个产品技能：Proxies、Web Unblocker、Web Scraper API、Agent Browser、Video Data。技能以目录形式提供结构化指令，供 AI 编码助手在写代码前加载产品的真实端点、请求载荷与参数名，避免凭猜测写代码。可通过 Claude Code 插件市场一键安装全部技能，或用 npx skills add 供其他 skills-aware agent 加载；运行时需按产品配置对应的用户名密码环境变量。Web Scraper API 仅面向存量客户，新集成指向另一仓库。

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

- 5 个产品技能一次安装：Proxies、Agent Browser、Web Unblocker、Video Data、Web Scraper API
- 技能提供产品的真实连接串、请求载荷与参数（非凭据、非服务进程）
- 支持 Claude Code 插件市场安装与 npx skills add 通用加载
- 与 Oxylabs MCP 服务器互补组合使用

## 适用场景

- 让 agent 写出能真实通过鉴权的代理连接串
- 为 40+ 目标站点构造 Web Scraper API 请求载荷
- 通过 CDP 用 Playwright/Puppeteer 驱动远程 agent 浏览器
- 抓取受保护页面或下载视频元数据/字幕

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Official agent skills for Oxylabs products. Each skill provides structured instructions that AI agents can use to i
> L16: An agent skill is a directory of instructions an AI coding assistant loads before it writes code.
> L21: This repository holds the official skills for **Proxies, Agent Browser, Web Unblocker, Video Data and

## 星数曲线

```mermaid
xychart-beta
    title "oxylabs/agent-skills 星数(近 13 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 864 --> 879
    line [877, 878, 873, 870, 869, 868, 869, 868, 866, 865, 866, 865, 865]
```

2026-11-13 877 → 2026-12-12 865（-12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `b4ae8440c89f` · [字段定义](../../DATASET.md)*
