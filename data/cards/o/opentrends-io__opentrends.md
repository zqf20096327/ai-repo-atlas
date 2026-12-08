# opentrends-io/opentrends

⭐ 72 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/opentrends-io/opentrends) · [官网](https://opentrends.io) · 组织维护 · 中文 README

**给用户与 AI 提供一手 AI/科技资讯的聚合雷达**

自托管的资讯聚合应用，聚合数百个一手信息源（RSS/RSSHub、Hacker News、GitHub Trending、Reddit、Product Hunt、知乎、掘金等），用 AI 翻译成读者母语并生成摘要，按主题页组织跨语言信息流。同时面向 agent 提供公开 JSON API、llms.txt、agent skill 与 MCP server。运行依赖 Bun 1.3.x 与 Cloudflare 运行时（D1/KV/Queues），本地开发经 Alchemy/Miniflare，云端部署需 Cloudflare 账号。LLM 端点通过环境变量配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 12 类信息源适配器，含知乎、掘金等中文平台
- AI 翻译与摘要，支持配置 LLM_BASE_URL/模型等参数
- 为 agent 提供 JSON API、llms.txt 与 MCP server
- 基于 Cloudflare D1/KV/Queues 与 Alchemy 部署

## 适用场景

- 在一个页面跟踪全球 AI 与科技一手资讯
- 用母语阅读外文源内容与摘要
- 让 agent 通过 MCP/API 读取每日趋势摘要

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: OpenTrends is an open-source AI trend-reading app for following first-party
> L20: - Fast AI summaries that condense noisy source updates into a readable brief
> L30:  MCP server (`packages/mcp`)

## 星数曲线

```mermaid
xychart-beta
    title "opentrends-io/opentrends 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 68 --> 71
    line [69, 70, 70]
```

2026-12-06 69 → 2026-12-08 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2f4d917187e4` · [字段定义](../../DATASET.md)*
