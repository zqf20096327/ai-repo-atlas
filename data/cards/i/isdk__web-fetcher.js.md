# isdk/web-fetcher.js

⭐ 25 · HTML · MIT · 推送 2026-11-16 · [GitHub](https://github.com/isdk/web-fetcher.js) · 组织维护 · 中文 README

**面向 AI agent 的声明式 JSON 网页自动化库**

Node.js/TypeScript 库，将网页抓取与交互简化为声明式 JSON 动作脚本：支持登录、填表、点击等多步工作流，并通过声明式 Schema 提取结构化数据。双引擎架构：http 模式（Cheerio）处理静态页面，browser 模式（Playwright）执行 JS 处理动态站点，可自动检测并升级引擎。browser 模式提供可选 antibot 标志（stealth Firefox/camoufox）以绕过 Cloudflare 等反爬检测，并支持贝塞尔曲线鼠标轨迹、打字延迟模拟等交互仿真。定位为面向任务的定点数据提取，非全站爬虫框架。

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

- 声明式 JSON 动作脚本定义多步工作流（登录/表单/点击）
- 双引擎：http（Cheerio）与 browser（Playwright），支持自动升级与重试策略
- antibot 模式使用 camoufox stealth Firefox 处理 Cloudflare 挑战
- 代理、会话状态持久化、HTTP 缓存（SWR 后台更新）等配置项

## 适用场景

- 让 AI agent 以 JSON 脚本抓取并提取指定页面的结构化数据
- 需要登录或交互后才能访问的动态站点数据提取
- 针对有反爬检测的站点执行带仿真交互的抓取任务

## 场景标签

`浏览器自动化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L13: > An AI-friendly web automation library that simplifies complex web interactions into a declarative JSON action scr
> L17: * **⚙️ Dual-Engine Architecture**: Choose between **`http`** mode (powered by Cheerio) for speed on static sites, o
> L18: * **📜 Declarative Action Scripts**: Define multi-step workflows (like logging in, filling forms, and clicking butto

## 星数曲线

```mermaid
xychart-beta
    title "isdk/web-fetcher.js 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-12-16", "2026-12-21"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-22 24 → 2026-12-21 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cab6a61fca18` · [字段定义](../../DATASET.md)*
