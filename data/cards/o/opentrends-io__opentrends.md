# opentrends-io/opentrends

⭐ 76 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/opentrends-io/opentrends) · [官网](https://opentrends.io) · 个人维护 · 中文 README

**自托管 AI 资讯雷达：一手源聚合、翻译、摘要，供人与 agent 阅读**

开源 AI/科技趋势阅读应用：聚合数百个一手信息源（RSS/RSSHub/Hacker News/GitHub Trending/Reddit/Product Hunt/知乎/掘金等适配器），用 LLM 做翻译与摘要，把同一事件跨来源合并、按主题页组织，支持 8 种语言的每日摘要。面向希望跨语言阅读一手信息的人和需要结构化数据的 agent：提供公开 JSON API、llms.txt、agent skill 与 MCP server（packages/mcp）。基于 Hono/TanStack Start，原生运行于 Cloudflare D1/KV/Queues，本地开发依赖 Bun 与 Alchemy；LLM 相关功能需自行配置 LLM_BASE_URL/API_KEY/MODEL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数百个一手来源的策展主题页与每日摘要（8 种语言）
- AI 翻译与 AI 摘要将嘈杂源更新浓缩为可读简报
- 为 agent 提供公开 JSON API、llms.txt、agent skill 与 MCP server
- 原生 Cloudflare D1/KV/Queues 运行时，支持自托管

## 适用场景

- 不切换多个站点和语言地追踪全球一手 AI/科技资讯
- 让 agent 通过 MCP server 或 JSON API 读取结构化的趋势摘要
- 自托管部署属于自己的信息雷达并接入自定义 LLM

## 场景标签

 · 领域:信息聚合/资讯工具

## 证据(README 行号)

> L20: - Fast AI summaries that condense noisy source updates into a readable brief
> L28: - Built for agents too: a public JSON API, the digest as structured data
> L30:  MCP server (`packages/mcp`)

## 星数曲线

```mermaid
xychart-beta
    title "opentrends-io/opentrends 星数(近 6 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2027-01-01", "2027-01-02"]
    y-axis "stars" 68 --> 77
    line [69, 70, 72, 74, 76, 76]
```

2026-12-06 69 → 2027-01-02 76（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cd4f6b1f87b3` · [字段定义](../../DATASET.md)*
