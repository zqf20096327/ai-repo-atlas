# strelov1/freehire

⭐ 4,175 · Go · MIT · 推送 2026-12-25 · [GitHub](https://github.com/strelov1/freehire) · [官网](https://freehire.me) · 个人维护

**开源技术职位搜索引擎：直接爬取公司 ATS 原始职位数据**

从公司官方招聘页（Workday、Greenhouse、Lever、Ashby、iCIMS 等 ATS 平台）直接爬取职位，规范化为统一 schema 并去重，提供分面搜索（地区、工作形式、资历、技能、薪资）。技术栈为 Go+Fiber、PostgreSQL+pgvector、Meilisearch、langchaingo，Docker Compose 一键启动全栈。提供公共 HTTP API、CLI、Telegram 订阅、MCP server、浏览器扩展与 SvelteKit Web 应用；面向求职者与开发者，后者可自托管或在其上构建。核心免费，AI 代投/CV 定制等功能为 $9/月 Pro。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直连 486 个来源适配器（176 个 ATS 平台），快照含 829 万+去重职位
- 统一 schema 归一化与跨版去重，链接指向原始职位页
- 公共 API 个人使用免 key，提供托管与本地 MCP server
- 分面搜索基于人工维护词典，非猜测抽取

## 适用场景

- 按地区、远程模式、资历直接搜索公司官方职位
- 自托管一套职位聚合与搜索服务
- 让 agent 通过 MCP 搜索职位
- 追踪投递状态与雇主回复

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L40: - **Straight from the source.** Every listing is crawled directly from a company's
> L69: **Pro ($9/month)** adds the AI that does the applying with you:
> L105: - **langchaingo** — LLM access over any OpenAI-compatible endpoint (no vendor baked in)

## 星数曲线

```mermaid
xychart-beta
    title "strelov1/freehire 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3718 --> 4216
    line [3759, 3775, 3788, 3794, 3808, 3832, 3864, 3858, 3874, 3880, 3932, 3969, 3983, 3987, 3994, 4001, 4014, 4021, 4029, 4039, 4060, 4070, 4085, 4097, 4123, 4151, 4175]
```

2026-11-27 3,759 → 2026-12-26 4,175（+416）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `23b817bef599` · [字段定义](../../DATASET.md)*
