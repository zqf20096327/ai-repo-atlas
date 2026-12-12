# oxylabs/agent-skills

⭐ 865 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/oxylabs/agent-skills) · 组织维护

**为 AI agent 提供 Oxylabs 代理与数据产品的官方技能包**

Oxylabs 官方发布的 agent skills 仓库，收录 Proxies、Web Unblocker、Web Scraper API、Agent Browser、Video Data 五个产品的技能目录。每个技能是一组结构化指令，AI 编码助手在写代码前加载，从中读取各产品的真实连接串、请求载荷与参数，以减少凭空编造 API 用法；认证通过 .env 环境变量配置用户名密码。Claude Code 可通过插件市场一键安装全部 5 个技能，其他 skills-aware agent 用 npx skills add 加载仓库；仓库另与 MCP 服务器方案互补，技能不含密钥、不需运行进程。Web Scraper API 仅对存量客户开放。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个产品技能打包为一个 Claude Code 插件安装
- 技能提供真实 endpoints、参数名、认证结构与输出格式
- 认证经 .env 环境变量，技能本身不含密钥
- 与 Oxylabs MCP 服务器互补组合使用

## 适用场景

- 让编码 agent 生成能通过认证的代理接入代码
- 为 40+ 目标构建 Web Scraper API 请求载荷
- 用 Playwright/Puppeteer 通过 CDP 自动化远程浏览器
- 采集 YouTube 元数据、字幕与频道数据

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `e77d4d9c4d19` · [字段定义](../../DATASET.md)*
