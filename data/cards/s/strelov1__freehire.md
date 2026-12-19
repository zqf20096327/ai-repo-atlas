# strelov1/freehire

⭐ 4,060 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/strelov1/freehire) · [官网](https://freehire.me) · 个人维护

**面向求职者与 AI agent 的公司官网直采职位搜索引擎**

从公司自有 ATS（Workday、Greenhouse、Lever、Ashby、iCIMS 等）直接爬取职位，统一 schema 去重后提供分面检索（地区、工作方式、资历、技能、薪资），聚合 8.2M+ 在招职位、486 个来源。除目录外还提供公开 HTTP API、CLI、MCP server、浏览器扩展，以及简历生成、投递跟踪与应用看板。技术栈为 Go + PostgreSQL/pgvector + Meilisearch + langchaingo，支持 Docker Compose 一键自托管。托管站免费，Pro 订阅（$5/月）提供简历定制、AI 助手、表单自动填写与后台自动投递。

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

- 486 个来源适配器直接爬取 1,026,809 家公司的招聘页
- 单一 schema 归一化与去重，链接回原始职位页
- 公开免鉴权 HTTP API 与面向 Claude Desktop/Code 的 MCP server
- langchaingo + Bifrost 网关接入任意 OpenAI 兼容端点

## 适用场景

- 直接从公司招聘页搜索并跟踪职位，避开猎头转发与失效链接
- 让 ChatGPT/Claude 等 agent 通过 MCP 或 API 检索职位
- 自托管整套爬取、索引与检索管道
- 用内置工具生成简历并跟踪投递进度

## 场景标签

`语义搜索` `网页抓取` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L40: - **Straight from the source.** Every listing is crawled directly from a company's
> L105: - **langchaingo** — LLM access over any OpenAI-compatible endpoint (no vendor baked in)
> L116: make up        # build + start the whole stack in Docker:

## 星数曲线

```mermaid
xychart-beta
    title "strelov1/freehire 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3546 --> 4083
    line [3590, 3610, 3620, 3636, 3663, 3726, 3759, 3775, 3788, 3794, 3808, 3832, 3864, 3858, 3874, 3880, 3932, 3969, 3983, 3987, 3994, 4001, 4014, 4021, 4029, 4039]
```

2026-11-20 3,590 → 2026-12-19 4,039（+449）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7698f8cfbc47` · [字段定义](../../DATASET.md)*
